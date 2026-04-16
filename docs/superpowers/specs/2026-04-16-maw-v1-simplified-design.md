# MAW v1 — Simplified Design

**Date:** 2026-04-16
**Status:** Approved (brainstorming complete)
**Source spec:** `PROJECT.md` (v0.1)
**Delivery approach:** Vertical Slice

---

## 1. Scope and Delivery Goal

### 1.1 What v1 Delivers

A working CLI tool that takes a GitHub Issue (or local backlog item), runs it through a `coding-pipeline` template using Claude Code and Codex, and produces a Pull Request. The user can supervise via a lightweight web dashboard and control workflows through the CLI.

### 1.2 What v1 Does NOT Deliver

- No Aider or other harnesses (only Claude Code + Codex)
- No Linear/Jira providers (only GitHub Issues + local file backlog)
- No composite quality scoring or trend tracking (validate scripts + LLM-as-judge phase)
- No tmux runtime (subprocess only)
- No conditional branching in templates (linear phases + loops only)
- No cross-workflow progress file (state machine + per-session handoffs only)
- No container isolation (git worktrees only; container isolation reserved as optional extension)
- No template gallery (ships with `coding-pipeline` only; users can author custom YAML templates)
- No webhook receiver (GitHub uses polling in v1)
- No plugin discovery or registration system (harnesses and sources are built-in modules)

### 1.3 The Demo Story

> "I label a GitHub issue `maw:queued`, run `maw daemon start`, and MAW picks it up, plans it, critiques the plan with Codex, implements with Claude Code in a retry loop, runs an adversarial review, and opens a PR — all while I watch on a dashboard."

---

## 2. Architecture

### 2.1 High-Level View

```
┌────────────────────────────────────────────────────────────┐
│                    HUMAN INTERFACE                         │
│   GitHub Issues ←→ Lightweight Web Dashboard (single page) │
│                 CLI: maw <noun> <verb>                     │
└──────────┬─────────────────────────────────┬───────────────┘
           │                                 │
           │        HTTP API / WS            │
           │                                 │
┌──────────▼─────────────────────────────────▼──────────────┐
│                      DAEMON (maw start)                    │
│  ┌────────────┐  ┌──────────┐  ┌────────────────────────┐ │
│  │ Event Bus  │  │  Config  │  │   Workflow Engine      │ │
│  │ (internal) │  │ Resolver │  │  (state machine +      │ │
│  │            │  │ (2-level)│  │   template executor)   │ │
│  └─────┬──────┘  └──────────┘  └────────────────────────┘ │
└────────┼───────────────────────────────────────────────────┘
         │
┌────────▼──────────────────────────────────────────────────┐
│              EXECUTION LAYER                               │
│  ┌────────────────────┐     ┌──────────────────────────┐  │
│  │  Harness Adapter    │     │   WorkItem Source        │  │
│  │  ┌──────────────┐   │     │   ┌──────────────────┐   │  │
│  │  │ Claude Code  │   │     │   │  GitHub Issues   │   │  │
│  │  ├──────────────┤   │     │   ├──────────────────┤   │  │
│  │  │    Codex     │   │     │   │  Local File      │   │  │
│  │  └──────────────┘   │     │   └──────────────────┘   │  │
│  └────────────────────┘     └──────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
         │
┌────────▼──────────────────────────────────────────────────┐
│              STATE LAYER (filesystem)                      │
│    .maw/state/{id}.json    .maw/handoffs/{id}/*.md         │
│    .maw/worktrees/{id}/    .maw/logs/{id}/*.log            │
└───────────────────────────────────────────────────────────┘
```

### 2.2 Key Deltas vs. Original Spec

| Original Spec | v1 Simplified |
|---|---|
| Six plugin slots (harness, runtime, provider, quality, notifier, dashboard) | Two adapter interfaces: `HarnessAdapter`, `WorkItemSource`. Everything else is built-in. |
| Four-level config cascade with merge strategies | Two levels (Global + Project) with shallow override; phase settings inline. |
| Quality Gate Engine with composite weighted scoring | `validate.sh` per phase (binary pass/fail). LLM-as-judge is a regular template phase. |
| Webhook receiver + polling + file watcher + CLI triggers | Polling + file watcher + CLI triggers (no webhook receiver in v1). |
| Tmux runtime (opt-in) | Subprocess only. |
| Append-only cross-workflow progress file | No progress file. State machine + per-session handoffs cover continuity. |
| ~8 monorepo packages | 4 packages. |

### 2.3 Monorepo Packages

- `@maw/core` — types, event bus, config resolver, state machine, template executor, harness adapters (Claude Code + Codex), workitem sources (GitHub + local)
- `@maw/cli` — CLI commands (Commander.js + Ink)
- `@maw/daemon` — long-lived process, HTTP/WS server, event producers (pollers, watchers), startup crash-recovery
- `@maw/web` — Next.js single-page dashboard

Harnesses and WorkItem sources live as modules inside `@maw/core` for v1. They can be extracted into their own packages when a third implementation lands (Aider, Linear, etc.).

---

## 3. Core Components

### 3.1 Event Bus

In-process EventEmitter3 inside the daemon. Typed events:

- `workitem.created`, `workitem.updated`
- `workflow.started`, `workflow.phase.started`, `workflow.phase.completed`, `workflow.phase.failed`, `workflow.completed`, `workflow.failed`
- `agent.session.started`, `agent.session.completed`
- `quality.check.passed`, `quality.check.failed`
- `approval.required`, `approval.received`

**Event sources in v1:**
- GitHub poller (interval configurable per project)
- Local-file watcher (`chokidar` on the backlog YAML)
- CLI triggers (HTTP → daemon)
- Internal producers (workflow engine emits phase lifecycle events)

**Not in v1:** webhook HTTP endpoint. Adding one later is additive — another event source plugs into the same bus.

### 3.2 Workflow Engine

Subscribes to `workitem.created`. Per work item, it:

1. Creates `.maw/state/{id}.json` with state `queued`
2. Creates git worktree: `git worktree add .maw/worktrees/{id} -b maw/{id}`
3. Loads the template YAML, resolves config (global → project → phase inline)
4. Executes phases in order, honoring loop groups and max iterations
5. Spawns harness subprocess per phase
6. After each phase: runs `validate.sh`, updates state JSON, emits events, writes handoff
7. On failure: retry (within budget), escalate, or halt per phase config
8. On approval gates: emits `approval.required`, pauses until `approval.received`

### 3.3 Harness Adapter

Internal interface (not a plugin system):

```typescript
interface HarnessAdapter {
  name: "claude-code" | "codex";
  spawn(params: SpawnParams): Promise<HarnessResult>;
}

interface SpawnParams {
  cwd: string;                       // worktree path
  prompt: string;                    // resolved skill + handoff
  maxTurns?: number;
  allowedTools?: string[];
  env: Record<string, string>;       // scoped secrets
  timeout: number;
}

interface HarnessResult {
  exitCode: number;
  stdout: string;
  stderr: string;
  durationMs: number;
  logPath: string;
}
```

Two implementations live side-by-side in `@maw/core`. When a third harness lands, the interface gets promoted to its own package.

### 3.4 Template Executor

Walks template YAML. Supports one control structure: `loop` groups with `max_iterations` and `on_exhausted: escalate | halt`.

Per phase:
1. Load skill directory (`SKILL.md`, `prompt.md`, `validate.sh`)
2. Build prompt = skill instructions + prior handoff + template variables
3. Invoke harness via adapter
4. Run `validate.sh` (if declared)
5. Write handoff document
6. Emit lifecycle events

### 3.5 State Machine

JSON file per workflow at `.maw/state/{id}.json`. States:

```
queued → planning → implementing → testing → reviewing → delivered → done
                                         ↓
                                     failed
```

Transitions fire on phase completion events. Backward transitions supported for retry loops. **Every transition writes the state file atomically** (write-then-rename). A daemon crash never leaves corrupted state.

### 3.6 Handoff Documents

Each agent session writes `.maw/handoffs/{workflow-id}/session-{timestamp}.md` on exit. Structured sections:

- **Accomplished** — what this session did
- **Remaining** — what's left for the next agent
- **Blockers** — concerns, failures, stuck points
- **Files Modified** — list with one-line change descriptions
- **Validation Results** — test output, lint results, etc.

Next phase's prompt includes the previous handoff verbatim. If the handoff exceeds a token budget, the oldest sections are truncated (newest sections preserved).

### 3.7 WorkItem Source

Tiny interface:

```typescript
interface WorkItemSource {
  name: "github" | "local";
  list(filter: Filter): Promise<WorkItem[]>;
  updateStatus(id: string, status: WorkItemStatus): Promise<void>;
  createPullRequest?(workItem: WorkItem, pr: PROptions): Promise<PRResult>;
}
```

- **GitHub**: polls the issues API at configurable interval, uses labels (`maw:queued`, `maw:planning`, …) for status, creates PRs via `gh` CLI.
- **Local**: reads YAML backlog file, uses `chokidar` to watch changes, updates statuses in the same file.

### 3.8 Dashboard (Web)

Single Next.js page served by the daemon. Shows:

- List of active workflows with current phase and status
- Log tail per workflow (follow mode)
- Approval gate buttons (approve / reject / request changes)
- Workflow detail view with phase-by-phase timeline

Real-time via WebSocket subscription to the event bus. **No Kanban, no charts, no tmux attachment.**

### 3.9 Config Resolution

Two levels:

- `~/.maw/config.yaml` — global defaults (preferred harness, secrets scoping, poll intervals)
- `./maw-project.yaml` — project config (template reference, workflow definitions, phase overrides)

Shallow merge: project keys override global keys. No per-key merge-strategy declarations. Per-phase overrides are expressed inline in the workflow YAML, not as a separate cascade level.

### 3.10 Secrets

Dotenv files with scoped injection:

- `~/.maw/.env` — global
- `./maw-project.env` — project (merges on top of global)

At harness-spawn time, only the keys declared in `secrets.harness_map` for that harness are included in the subprocess environment. `GITHUB_TOKEN` is available globally for the WorkItem source.

### 3.11 Git Isolation

Worktrees via `simple-git`:

```bash
git worktree add .maw/worktrees/{workflow-id} -b maw/{workflow-id}
```

Worktrees cleaned up after PR merge. Container isolation is **not** built in v1 but is a designed extension point — a future `isolation: container` flag on the workflow config could layer Docker on top without restructuring.

---

## 4. Data Flow — End-to-End Walkthrough

**1. User labels GitHub issue with `maw:queued`.**

**2. GitHub poller (inside daemon) discovers it.**
- Polls issues every N seconds (default 60)
- Emits `workitem.created` with normalized `WorkItem`

**3. Workflow Engine receives the event.**
- Creates `.maw/state/{id}.json` with state `queued`
- Creates git worktree
- Loads `coding-pipeline` template, resolves config
- Transitions state to `planning`, emits `workflow.phase.started`

**4. Phase `describe` (Claude Code).**
- Adapter spawns Claude Code with prompt = describe skill + issue body
- Writes a plan file in the worktree
- `validate.sh` checks plan file exists and is well-formed
- Handoff written, state transitions to `planned`

**5. Phase `critique` (Codex).**
- Codex reviews the plan
- Produces critique report
- `validate.sh` checks verdict
- Handoff written, state transitions to `critiqued`

**6. Phase `implement` (loop — Claude Code).**
- `max_iterations: 5`
- Inner phases: `code` → `test` → `correct`
- On test pass: `exit_loop`, proceed
- On max iterations: `on_exhausted: escalate` → emits `approval.required`

**7. Phase `adversarial-review` (Codex as LLM judge).**
- Codex reviews full diff
- `validate.sh` parses verdict
- On failure: `retry` back to implement loop (budget 1)

**8. Phase `deliver` (Claude Code) — approval gate.**
- Emits `approval.required`, workflow pauses
- Dashboard shows approve/reject button
- On approve: Claude creates PR via `gh pr create`
- WorkItem source updates issue label to `maw:done`, links PR URL
- State transitions to `done`

**9. Cleanup.**
- After PR merge (detected by polling): `git worktree remove .maw/worktrees/{id}`
- State file moves to `.maw/state/archive/`

### Throughout:
- Dashboard receives events via WebSocket and updates live
- Every agent session streams stdout to `.maw/logs/{id}/session-{timestamp}.log`
- `maw workflow status {id}` and `maw agent logs {id}` read the same files

### Crash resilience:
The daemon can crash and restart at any point. On startup it scans `.maw/state/` for non-terminal workflows and resumes each one from its last recorded phase. **The filesystem is the truth; the daemon is stateless coordination.**

---

## 5. Error Handling and Testing

### 5.1 Error Handling

**Agent session failures.** Harness exits non-zero, times out, or fails `validate.sh` → apply phase's `on_failure`:
- `retry` — new session within `retry_budget`, handoff notes the failure
- `escalate` — pause, emit `approval.required` with failure context
- `halt` — mark workflow `failed`, archive state, surface in dashboard

**Daemon crashes.** On startup, scan `.maw/state/` for non-terminal workflows. For each: read last state, check for orphaned subprocess via PID file, resume from last completed phase or retry the interrupted one.

**Worktree conflicts.** Existing worktree path at workflow start → fail fast with clear error. Require explicit `--force` or manual cleanup.

**GitHub API failures.** Poll errors → exponential backoff. Status-update / PR-create failures → mark phase failed and escalate. Never silently drop a state change.

**Secret resolution failures.** Missing required key at spawn time → fail with clear message naming the key and its scope.

**Validation script errors.** Non-zero exit from `validate.sh` = validation failure (not an error). Missing script = "no validation" (auto-pass). Script must exist if referenced by name in the template.

### 5.2 Testing Strategy

**Unit tests** (`@maw/core`):
- Config resolver: merge semantics, phase override resolution
- State machine: transitions, persistence, crash-recovery scan
- Template executor: phase sequencing, loop behavior, approval gate pausing
- Event bus: subscription semantics, typed event contracts
- Handoff builder: token budget truncation

**Integration tests** (real filesystem, mocked harnesses):
- Full workflow execution with scripted mock `HarnessAdapter`
- Crash recovery: kill daemon mid-phase, restart, verify resume
- Concurrent workflows: two workflows in separate worktrees, no cross-contamination
- GitHub source: against fake GitHub API server (`nock`)
- Local source: real YAML file, verify `chokidar`-driven events

**End-to-end tests** (real harnesses, local file source):
- Run `coding-pipeline` against a fixture repo with trivial work item
- Verify PR-equivalent artifact is created
- Marked as slow, run in CI on demand

**Not tested in v1:**
- Quality score accuracy (no scoring system)
- Multi-harness handoff beyond Claude↔Codex (only two exist)
- Dashboard visual regressions (single page, manual review)

---

## 6. Directory Layout

### Project structure produced by `maw init`:

```
project-root/
  maw-project.yaml             # Project config + workflow definitions
  maw-project.env              # Project secrets (gitignored)
  .maw/
    templates/                 # Project-specific templates
      coding-pipeline.yaml
    skills/                    # Project-specific skills
      describe/
        SKILL.md
        prompt.md
        validate.sh
      critique/
      implement/
      test/
      correct/
      adversarial-review/
      deliver/
    state/                     # Workflow state machines
      {workflow-id}.json
      archive/                 # Completed workflows
    handoffs/                  # Session handoff documents
      {workflow-id}/
        session-{timestamp}.md
    logs/                      # Agent session logs (gitignored)
    worktrees/                 # Git worktrees (gitignored)
  .gitignore                   # Includes .maw/worktrees/, .maw/logs/, maw-project.env
```

### Global install:

```
~/.maw/
  config.yaml                  # Global config
  .env                         # Global secrets
```

No `templates/`, `skills/`, or `plugins/` in the global install for v1 — all templates and skills are project-local.

---

## 7. CLI Surface (v1 only)

```
maw init                       # Interactive wizard → sets up coding-pipeline
maw daemon start               # Start daemon (foreground or background)
maw daemon stop
maw daemon status

maw workflow run <workitem-id> # Start a workflow for a specific work item
maw workflow list              # List active workflows
maw workflow status <id>       # Show detailed status
maw workflow cancel <id>       # Cancel and clean up

maw agent logs <session-id>    # Stream logs from an agent session

maw config show                # Show resolved config for current project
maw config validate            # Validate config files

maw dashboard                  # Open the dashboard in the browser
```

**Deferred beyond v1:** pause/resume, agent kill, template list/create/validate, quality report/check, approval-gate manipulation via CLI (use the dashboard).

---

## 8. Non-Goals and Future Extensions

### Designed-in extension points (not built in v1)

- **Third harness:** `HarnessAdapter` interface is already the right shape; add a new implementation and map it in config.
- **Third WorkItem source:** same — add implementation, register by name.
- **Webhook receiver:** another event producer feeding the same bus.
- **Container isolation:** layer on top of worktrees; gated by workflow config.
- **Composite quality scoring:** wrap the `validate.sh` results in a scoring layer; no existing behavior breaks.
- **Template composition & conditional branches:** extend the template executor; linear + loop remains a subset.

### Explicit non-goals for v1

- Concurrent workflow scheduling / limits (parallel is fine; policy is not)
- Remote agent execution (SSH, cloud VMs)
- Plugin marketplace / registry
- Team collaboration features
- Quality trend tracking
- Per-harness quality comparison

---

## 9. References

See `PROJECT.md` section 15 references, plus:
- `docs/superpowers/specs/2026-04-16-maw-v1-decisions.md` — brainstorming decision log
- `docs/superpowers/plans/2026-04-16-maw-v1-implementation-plan.md` — implementation plan
