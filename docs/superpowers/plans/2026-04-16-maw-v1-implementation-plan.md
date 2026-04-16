# MAW v1 — Implementation Plan (Vertical Slice)

**Date:** 2026-04-16
**Design doc:** `docs/superpowers/specs/2026-04-16-maw-v1-simplified-design.md`
**Approach:** Vertical Slice — build every layer narrowly but end-to-end before widening.

---

## Plan Principles

1. **Every milestone ends with something runnable.** No milestone finishes with "code exists but can't be exercised."
2. **Mock boundaries before implementing them.** Each new integration starts with a fake that the calling code can use; real implementation lands in a follow-up step.
3. **Real fixtures over elaborate frameworks.** For integration tests, real YAML files, real git repos, real filesystem — mocked only where cost or non-determinism forces it.
4. **Tests land with the code that needs them.** No "testing pass" milestone at the end.
5. **The vertical slice is: one template, two harnesses, two WorkItem sources, the daemon, the dashboard.** Everything else is explicitly deferred.

---

## Milestones

Each milestone is a shippable increment. The earlier milestones build the spine; later milestones layer surfaces on top.

### M0 — Repo Scaffolding

**Goal:** Monorepo skeleton, tooling, conventions in place.

**Deliverables:**
- pnpm workspace with `@maw/core`, `@maw/cli`, `@maw/daemon`, `@maw/web`
- TypeScript project references, strict mode
- Vitest wired up at root
- Biome or ESLint + Prettier for formatting
- `.gitignore` covers `.maw/worktrees/`, `.maw/logs/`, `*.env` (except `*.env.example`)
- README with a one-paragraph what/why and a setup command

**Exit criterion:** `pnpm install && pnpm build && pnpm test` succeeds on an empty test suite.

---

### M1 — State Machine and Config Resolver

**Goal:** The two pure-logic modules that everything else depends on.

**Deliverables:**
- `@maw/core/state-machine`: load/save state JSON with atomic write, typed transitions, crash-recovery scan helper
- `@maw/core/config-resolver`: load global + project YAML, shallow merge, phase-inline override resolution
- Unit tests for both, including atomic write under simulated crash (write, kill, verify on-disk validity)

**Exit criterion:** Given fixture YAML and state files, the resolver produces expected resolved config and the state machine performs expected transitions. Coverage ≥ 90%.

---

### M2 — Harness Adapter Interface + Claude Code Implementation

**Goal:** We can spawn Claude Code from code, with a prompt, and get back structured output.

**Deliverables:**
- `HarnessAdapter` interface in `@maw/core`
- Claude Code adapter: builds CLI args, spawns subprocess, captures stdout/stderr, writes log file, returns `HarnessResult`
- `env` scoping helper (filter env vars by allowed key list)
- Unit tests with a **fake** subprocess shim (inject a child_process factory)
- Integration test that actually invokes `claude -p "echo hello"` (skipped if `claude` CLI not on PATH, marked slow)

**Exit criterion:** A test harness can spawn Claude Code, pass a prompt, and receive a structured result.

---

### M3 — Template Executor (Linear Phases, No Loops)

**Goal:** Execute a hardcoded template YAML against a fake harness adapter, phase by phase.

**Deliverables:**
- `@maw/core/template-executor`: YAML loader, phase iterator, per-phase orchestration (load skill, build prompt, invoke harness, run `validate.sh`, emit events)
- `@maw/core/events`: typed event bus (EventEmitter3 wrapper with typed `emit`/`on`)
- Skill loader: reads `SKILL.md`, `prompt.md`, `validate.sh` from a directory
- Prompt builder: merges skill + handoff stub + template variables
- Validate runner: spawns the script, interprets exit code
- Integration test: a fixture template with 3 linear phases executes against a fake `HarnessAdapter` returning scripted outputs; verify phases run in order and events fire correctly

**Exit criterion:** `executor.run(template, workItem)` completes a 3-phase linear template against the fake harness, emitting all expected events.

---

### M4 — Handoff Documents

**Goal:** Continuity across sessions via structured handoff files.

**Deliverables:**
- Handoff writer: structured Markdown with required sections
- Handoff reader: parses previous handoff into a typed object
- Prompt builder now includes prior handoff verbatim (with token-budget truncation of oldest sections)
- Unit tests for writer/reader round-trip and truncation behavior
- Integration test updated: 3-phase template where each phase reads the previous handoff and produces its own

**Exit criterion:** A phase receives the preceding phase's handoff in its prompt. Oldest sections drop first under budget pressure.

---

### M5 — Loop Groups in Template Executor

**Goal:** Retry loops work (the `implement` phase from `coding-pipeline`).

**Deliverables:**
- Template parser extended to recognize `loop` blocks with `max_iterations` and `on_exhausted`
- Executor handles loop semantics: inner phases run in order; any phase can request `exit_loop` via its validate script returning a sentinel; on max iterations, apply `on_exhausted`
- Integration test: a loop with `code → test → correct`, scripted to fail twice then pass, completes successfully on the third iteration
- Integration test: a loop that never passes hits `max_iterations` and escalates

**Exit criterion:** Both loop scenarios (eventual success, exhaustion) pass. Events fire correctly for each iteration.

---

### M6 — Workflow Engine + Git Worktree Lifecycle

**Goal:** A workflow can be started from a `WorkItem` object, runs end-to-end in its own worktree, cleans up on exit.

**Deliverables:**
- `@maw/core/workflow-engine`: subscribes to `workitem.created`, creates worktree, invokes template executor, handles phase failures per config (retry/escalate/halt), cleans up on completion
- Integration with `simple-git` for worktree creation and removal
- Integration test: start a workflow from a `WorkItem`, verify worktree is created, executor runs, worktree cleaned up
- Integration test: concurrent workflows — two `workitem.created` events fire simultaneously, both complete without cross-contamination, final state is correct for both

**Exit criterion:** Two concurrent workflows complete correctly against fake harnesses. Worktrees are created and cleaned up.

---

### M7 — Codex Harness Adapter

**Goal:** Second harness available; validates the adapter interface is honest.

**Deliverables:**
- Codex adapter in `@maw/core` (alongside Claude Code)
- Any interface tweaks discovered by the second implementation go back into `HarnessAdapter`
- Integration test: a template that assigns one phase to Claude Code and the next to Codex executes correctly
- Slow integration test invoking real `codex` CLI (skipped if not on PATH)

**Exit criterion:** A multi-harness template runs end-to-end.

---

### M8 — WorkItem Sources: Local File

**Goal:** Zero-setup path — workflows run from a local YAML backlog file.

**Deliverables:**
- `WorkItemSource` interface in `@maw/core`
- Local file source: reads YAML backlog, uses `chokidar` to watch changes, emits `workitem.created` when a new entry appears with status `queued`, updates status by rewriting the YAML
- Integration test: create a backlog file with one queued item, start the source, verify event fires and workflow runs

**Exit criterion:** Workflow runs triggered by filesystem changes to the backlog file.

---

### M9 — WorkItem Sources: GitHub Issues

**Goal:** Real-world intake — label a GitHub issue, workflow runs.

**Deliverables:**
- GitHub source: polls issues API at configurable interval, maps labels to status enum, updates labels, creates PRs via `gh` CLI
- Exponential backoff on API failures
- Integration test against `nock`-mocked GitHub API: labeled issue → workflow runs → PR creation call is made
- Manual-test harness: a `pnpm maw:smoke` that runs against a real test repo (requires `GITHUB_TOKEN` and `gh` CLI)

**Exit criterion:** A labeled issue on a real repo triggers a workflow that creates a real PR.

---

### M10 — Daemon Process

**Goal:** Long-lived process that wires everything together.

**Deliverables:**
- `@maw/daemon`: startup, signal handling, crash-recovery scan, shutdown
- Loads config, registers WorkItem sources, event producers, workflow engine
- Writes a PID file; `daemon start` detects existing daemon and refuses to double-start
- `daemon stop` sends SIGTERM; daemon finishes in-flight workflows or aborts cleanly based on config
- Unit tests for startup/shutdown and crash-recovery
- Integration test: start daemon, write a backlog entry, observe workflow completion in logs, stop daemon

**Exit criterion:** Daemon runs as a background process on macOS/Linux. Crash recovery works — kill -9 the daemon mid-workflow, restart, workflow resumes.

---

### M11 — CLI

**Goal:** User-facing commands that talk to the daemon via HTTP/Unix socket.

**Deliverables:**
- `@maw/cli` using Commander.js
- Commands: `maw init`, `maw daemon start|stop|status`, `maw workflow run|list|status|cancel`, `maw agent logs <id>`, `maw config show|validate`, `maw dashboard`
- `init` is an Ink-based interactive wizard: repo path, tracker provider, harness selection, template selection, generates config and skills
- HTTP client module for CLI↔daemon communication
- Integration tests: each command works against a running daemon (daemon started in a fixture test harness)

**Exit criterion:** `maw init` scaffolds a project; `maw daemon start` launches the daemon; `maw workflow run <id>` triggers a workflow; `maw workflow status <id>` reflects live state.

---

### M12 — `coding-pipeline` Template + Skills

**Goal:** A real, working template that implements the demo story.

**Deliverables:**
- `templates/coding-pipeline.yaml`: phases `describe → critique → implement (loop) → adversarial-review → deliver`
- Skills for each phase: `SKILL.md`, `prompt.md`, `validate.sh`
- `describe` produces a plan file; `critique` produces a verdict; `implement` loop does code→test→correct; `adversarial-review` produces a verdict; `deliver` creates the PR
- `deliver` has `approval_gate: true`
- Fixture repo with a trivial work item to run the template against
- End-to-end test (slow, manual-gated): run the template against the fixture repo and verify a PR is created

**Exit criterion:** Running `maw workflow run <fixture-item-id>` completes all phases and creates a PR. Logs and handoffs exist in `.maw/`.

---

### M13 — HTTP/WS Server in Daemon

**Goal:** Dashboard and CLI can talk to the daemon over the network.

**Deliverables:**
- HTTP server (e.g., `fastify`) on a configurable port
- Endpoints: `GET /workflows`, `GET /workflows/:id`, `GET /workflows/:id/logs` (streaming), `POST /workflows/:id/approve`, `POST /workflows/:id/reject`
- WebSocket endpoint: subscribes to the event bus and forwards typed events
- Unix socket variant for CLI (bypass HTTP for local calls; same router)
- Integration tests for each endpoint and for WS subscription

**Exit criterion:** A test client can subscribe via WS and receive real workflow events; HTTP endpoints return correct state.

---

### M14 — Web Dashboard

**Goal:** Supervise workflows in the browser.

**Deliverables:**
- `@maw/web`: Next.js single-page app
- Views: workflow list with current phase, workflow detail with phase timeline, log tail, approve/reject buttons
- WebSocket client wired to daemon
- Minimal styling — function over form for v1
- Playwright test: dashboard loads, shows active workflows, approve button fires correct API call

**Exit criterion:** `maw dashboard` opens a browser tab showing the running workflow, updating in real time.

---

### M15 — End-to-End Acceptance

**Goal:** The demo story runs unattended.

**Deliverables:**
- Automated acceptance script that: creates a GitHub issue on a test repo, labels it `maw:queued`, starts the daemon, waits for workflow to reach approval gate, approves via API, verifies PR is created and issue is labeled `maw:done`
- Runs in CI on a schedule (not every commit — too slow/expensive)
- Documentation of failure modes and how to investigate via logs/handoffs

**Exit criterion:** The demo story runs green on CI at least once.

---

## Dependency Graph

```
M0 ─┬─ M1 ─┬─ M2 ─┬─ M3 ─┬─ M4 ─┬─ M5 ─┬─ M6 ─┬─ M7 ──┬─ M12 ─┐
    │      │      │      │      │      │      │       │       │
    │      │      │      │      │      │      ├─ M8 ──┤       │
    │      │      │      │      │      │      ├─ M9 ──┤       │
    │      │      │      │      │      │      │       │       │
    │      │      │      │      │      │      └─ M10 ─┼─ M11 ─┤
    │      │      │      │      │      │              │       │
    │      │      │      │      │      │              └─ M13 ─┼─ M14 ─ M15
```

- **M0–M6** are the core vertical: state, config, harness, executor, handoffs, loops, workflow engine, worktrees.
- **M7, M8, M9** widen the adapters (second harness, two WorkItem sources). Independent of each other — can be parallelized.
- **M10–M11** wrap the core in a daemon and CLI.
- **M12** delivers the real template.
- **M13–M14** add the dashboard surface.
- **M15** proves the whole thing works unattended.

---

## Out of Scope for v1

See design doc § 8 for the full list. Shortlist:
- Aider harness
- Linear / Jira providers
- Tmux runtime
- Composite quality scoring / trend tracking
- Webhook receiver
- Conditional branches in templates
- Pause / resume workflows
- Concurrent workflow scheduling limits
- Container isolation
- Plugin marketplace

Each of these is designed as an additive extension, not a rewrite.

---

## Build Order Notes

- **Keep the fake `HarnessAdapter` around forever.** It's the backbone of fast integration tests. Real-harness tests are always slower and flakier.
- **Don't skip M1 atomic-write tests.** Crash-recovery correctness depends on the guarantee that state files are never partially written.
- **Resist adding plugin discovery before M15.** The spec's abstractions are designed to survive that migration; don't pay the cost before it's needed.
- **The dashboard (M14) is the last surface, not the first.** Everything visible in the dashboard is driven by events from the core — build the core events first; dashboard follows.

---

## Tracking

Each milestone should land as its own PR with:
- Code + tests
- Updated progress note in the design doc if scope shifted
- Manual smoke-test result documented in the PR body (what was run, what the output was)

---

## References

- Design: `docs/superpowers/specs/2026-04-16-maw-v1-simplified-design.md`
- Decisions: `docs/superpowers/specs/2026-04-16-maw-v1-decisions.md`
- Original spec: `PROJECT.md`
