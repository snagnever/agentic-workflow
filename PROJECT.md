# MAW — Multi Agentic Workflow

## Project Specification v0.1

---

## 1. What is MAW

MAW is a framework and CLI tool for orchestrating simultaneous agentic workflows. It coordinates fleets of AI coding agents — across multiple harnesses (Claude Code, Codex, Aider, and others) — through template-driven pipelines, while keeping humans in the loop at the boundaries.

MAW is a **coordination layer**, not an API wrapper. It shells out to official provider CLIs to remain TOS-compliant and harness-agnostic. The orchestrator's job is to decide *what* runs *when* on *which* harness, manage state across context windows, enforce quality, and surface results to humans.

---

## 2. Philosophy

### 2.1 Multi-Agent, Multi-Harness

MAW treats agents and harnesses as interchangeable execution engines. A workflow step can target Claude Code for implementation, Codex for review, or Aider for quick fixes — configured per step, not hardcoded. New harnesses are added via plugins without changing core logic.

All agent invocation happens by shelling out to official provider CLIs (`claude`, `codex`, `aider`). MAW never calls provider APIs directly. This ensures TOS compliance, lets each CLI manage its own context compaction and session handling, and means MAW works with any tool that has a CLI interface.

### 2.2 Cascading Configuration

Configuration flows through a strict hierarchy: **Global → Project → Workflow → Step**. Each level inherits from its parent and can override specific keys. Different key types use different merge strategies:

- **Replace keys** (e.g., `model`, `harness`): child value fully replaces parent
- **Merge keys** (e.g., `allowed_tools`, `env`): child values merge with parent's set
- **Append keys** (e.g., `validation_checks`, `quality_gates`): child values accumulate on top of parent's

Configuration is resolved at runtime by a resolver that walks the chain at agent spawn time and produces a flat, resolved config object. Agents never see the cascade — only the final resolved config.

### 2.3 Clean Context

Every agent session starts with a clean, well-structured context. MAW maintains continuity across context windows through three layered mechanisms, each operating at a different scope:

- **State machine** (workflow-level): tracks which phase the workflow is in, what's completed, what's next
- **Handoff documents** (session-level): each agent session produces a structured handoff artifact describing what was done, what's left, and any blockers
- **Progress files** (project-level): append-only history of all work across all workflows, providing broad context

### 2.4 Verification Over Generation

Generating code is the easy part. Verifying it works is the bottleneck. MAW's quality system is multi-layered:

- **Feedforward controls** (guides): linters, architectural constraints, style rules, and skill instructions that steer agents *before* they act
- **Feedback controls** (sensors): tests, CI checks, browser automation that catch problems *after* the agent acts, with self-healing retry loops
- **LLM-as-judge**: a separate agent (potentially on a different model) reviews output for things automated tools miss
- **Architectural constraints as code**: enforced via custom linters and structural tests that agents must pass

### 2.5 Harness Engineering Principles

MAW embodies the emerging discipline of harness engineering — the insight that the model is commodity; the harness is the moat. MAW's design is informed by:

- **Anthropic's long-running agent patterns**: initializer agents, progress files, incremental feature-by-feature work, structured JSON for feature tracking
- **OpenAI's harness engineering**: AGENTS.md as table of contents (not encyclopedia), layered architecture enforced by linters, garbage collection agents, docs/ as the system of record
- **Composio's agent orchestrator**: plugin-based architecture, event-driven reactions, git worktree isolation, stateful orchestration
- **Thoughtworks' feedforward/feedback model**: guides anticipate mistakes, sensors detect them, the combination produces self-correcting agents

---

## 3. Topology

### 3.1 Hierarchy

```
Global Config
  └── Project
        ├── Workflow A (independent, own worktree)
        │     ├── Phase 1: Describe / Plan
        │     ├── Phase 2: Critique
        │     ├── Phase 3: Implement
        │     │     └── Loop [implement → test → correct] (max N)
        │     ├── Phase 4: Validate
        │     ├── Phase 5: Adversarial Review
        │     └── Phase 6: Deliver (PR)
        │
        ├── Workflow B (independent, own worktree)
        │     └── ... (different template, same structure)
        │
        └── Workflow C
              └── ...
```

### 3.2 Core Concepts

**Project**: A codebase (repository) with MAW configuration. Contains one or more workflows running in parallel.

**Workflow**: An independently-executing pipeline that takes a WorkItem from intake to delivery. Each workflow runs in its own git worktree and branch. Workflows within a project are independent — no cross-workflow dependencies.

**Phase**: A named stage within a workflow's pipeline. Phases execute in order, with support for conditional branches and loop groups. Each phase declares its harness, prompt/skill, and success criteria.

**Step**: The atomic unit of work within a phase. A phase may contain a single step or a loop of steps (e.g., implement → test → correct, max 5 iterations).

**WorkItem**: A tracker-agnostic unit of work. Normalized from GitHub Issues, Linear issues, Jira tickets, or a local backlog file through a provider plugin interface.

**Harness**: An AI coding agent CLI (Claude Code, Codex, Aider, etc.) invoked as a subprocess. MAW treats harnesses as opaque execution engines.

**Skill**: A directory containing an instruction markdown file, optional tool configs, and validation scripts. Skills provide task-specific context to agents. They are additive — the repo's native agent files (CLAUDE.md, AGENTS.md) are loaded by the provider CLI itself; skills add instructions on top.

**Template**: A reusable, composable workflow definition in YAML. Templates define the phase sequence, harness assignments, loop groups, and quality gates.

---

## 4. Architecture

### 4.1 High-Level Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                      HUMAN INTERFACE                         │
│   Issue Tracker ←→ Dashboard (Kanban + Pipeline + Console)   │
│                      CLI: maw <noun> <verb>                  │
└──────────┬───────────────────────────────────┬───────────────┘
           │                                   │
    ┌──────▼──────┐                    ┌──────▼──────┐
    │  EVENT BUS  │                    │   CONFIG    │
    │  (internal) │                    │  RESOLVER   │
    └──────┬──────┘                    └──────┬──────┘
           │                                   │
    ┌──────▼──────────────────────────────────▼────────┐
    │                  ORCHESTRATOR                     │
    │  ┌───────────┐  ┌──────────┐  ┌───────────────┐ │
    │  │ Workflow   │  │ State    │  │ Quality       │ │
    │  │ Engine     │  │ Manager  │  │ Gate Engine   │ │
    │  └─────┬─────┘  └──────────┘  └───────────────┘ │
    └────────┼─────────────────────────────────────────┘
             │
    ┌────────▼──────────────────────────────────────┐
    │              RUNTIME LAYER                     │
    │  ┌─────────────┐  ┌────────────────────────┐  │
    │  │  Subprocess  │  │  Tmux (opt-in plugin)  │  │
    │  │  (default)   │  │                        │  │
    │  └──────┬───────┘  └────────────┬───────────┘  │
    └─────────┼───────────────────────┼──────────────┘
              │                       │
    ┌─────────▼───────────────────────▼──────────────┐
    │              HARNESS PLUGINS                    │
    │  ┌──────────┐ ┌──────────┐ ┌────────────────┐  │
    │  │  Claude   │ │  Codex   │ │  Aider / Other │  │
    │  │  Code     │ │  CLI     │ │                │  │
    │  └──────────┘ └──────────┘ └────────────────┘  │
    └────────────────────────────────────────────────┘
              │
    ┌─────────▼──────────────────────────────────────┐
    │              PROVIDER PLUGINS                   │
    │  ┌──────────┐ ┌──────────┐ ┌────────────────┐  │
    │  │  GitHub   │ │  Linear  │ │  Local File    │  │
    │  └──────────┘ └──────────┘ └────────────────┘  │
    └────────────────────────────────────────────────┘
```

### 4.2 Plugin System

MAW uses a plugin architecture with six plugin slots:

| Slot | Purpose | Examples |
|------|---------|----------|
| **Harness** | AI agent CLI adapter | `claude-code`, `codex`, `aider`, `custom` |
| **Runtime** | Agent execution environment | `subprocess` (default), `tmux` |
| **Provider** | WorkItem source/sink | `github`, `linear`, `jira`, `local-file` |
| **Quality** | Validation checks | `lint`, `typecheck`, `test`, `coverage`, `llm-judge` |
| **Notifier** | Human notification channel | `desktop`, `slack`, `webhook` |
| **Dashboard** | Supervision UI | `web` (default), `terminal` |

Each plugin implements a typed interface defined in `@maw/core`. Plugins are discovered via a naming convention (`@maw/harness-claude-code`, `@maw/provider-github`, etc.) or registered explicitly in config.

### 4.3 Event Bus

The orchestrator is event-driven internally. Event sources (file watcher, webhook listener, polling loop, manual CLI trigger) emit typed events onto an internal event bus. Workflow triggers subscribe to specific event patterns.

Core event types:

- `workitem.created` — new WorkItem available
- `workitem.updated` — WorkItem changed in tracker
- `workflow.phase.completed` — a phase finished (success or failure)
- `workflow.phase.failed` — a phase exhausted its retry budget
- `agent.session.started` — an agent subprocess was spawned
- `agent.session.completed` — an agent subprocess exited
- `quality.check.passed` — a quality gate passed
- `quality.check.failed` — a quality gate failed
- `approval.required` — a human gate was reached
- `approval.received` — a human approved or rejected

### 4.4 Configuration Resolution

Configuration is defined at four levels:

```
~/.maw/config.yaml              # Global defaults
./maw-project.yaml              # Project-level
./maw-project.yaml#workflows[]  # Workflow-level
./maw-project.yaml#phases[]     # Phase/step-level
```

At agent spawn time, the Config Resolver:

1. Loads global config
2. Deep-merges project config on top (respecting per-key merge strategies)
3. Deep-merges workflow config on top
4. Deep-merges phase/step config on top
5. Produces a flat, resolved config object

```yaml
# Example merge strategy declarations (in global config)
config_schema:
  model:          { strategy: replace }
  harness:        { strategy: replace }
  max_turns:      { strategy: replace }
  allowed_tools:  { strategy: merge }
  env:            { strategy: merge }
  quality_checks: { strategy: append }
  quality_gates:  { strategy: append }
  skills:         { strategy: append }
```

### 4.5 State Management

#### Workflow State Machine

Each workflow maintains a state machine persisted as a JSON file in the worktree:

```
.maw/state.json
```

States:

```
queued → planning → planned → implementing → testing → correcting
    → validating → reviewing → delivered → done
```

Transitions are triggered by phase completion events. The state machine supports:

- Forward transitions (normal flow)
- Backward transitions (retry loops: testing → correcting → testing)
- Skip transitions (optional phases)
- Halt transitions (approval gates, fatal failures)

#### Session Handoff Documents

Each agent session writes a handoff document on exit:

```
.maw/handoffs/session-{timestamp}.md
```

Contains:

- What was accomplished
- What remains to be done
- Blockers or concerns
- Files modified
- Tests run and their results

#### Project Progress File

An append-only log across all workflows:

```
.maw/progress.log
```

Each entry includes timestamp, workflow ID, phase, agent, harness, summary of work done, and quality scores.

### 4.6 Git Isolation

Each workflow gets its own git worktree:

```bash
git worktree add .maw/worktrees/{workflow-id} -b maw/{workflow-id}
```

Worktrees are created at workflow start and cleaned up after merge. This provides full isolation — workflows cannot interfere with each other's working state.

---

## 5. Workflow Templates

### 5.1 Template Structure

Templates are YAML files combining linear stage definitions with composable building blocks:

```yaml
# templates/coding-pipeline.yaml
name: coding-pipeline
description: Full implementation pipeline with adversarial review
version: "1.0"

phases:
  - name: describe
    harness: claude-code
    skill: skills/describe
    success: plan_file_exists
    approval_gate: false

  - name: critique
    harness: codex
    skill: skills/critique
    success: critique_approved

  - name: implement
    loop:
      phases:
        - name: code
          harness: claude-code
          skill: skills/implement
          success: compiles
        - name: test
          harness: claude-code
          skill: skills/test
          success: tests_pass
        - name: correct
          harness: claude-code
          skill: skills/correct
          success: tests_pass
          on_success: exit_loop
      max_iterations: 5
      on_exhausted: escalate

  - name: adversarial-review
    harness: codex
    skill: skills/adversarial-review
    success: review_approved

  - name: deliver
    harness: claude-code
    skill: skills/deliver
    success: pr_created
    approval_gate: true
```

### 5.2 Composable Stage Blocks

Each phase references a **skill directory**:

```
skills/
  describe/
    SKILL.md          # Instructions for the agent
    prompt.md         # Prompt template with {{variables}}
    validate.sh       # Success criteria script (exit 0 = pass)
  implement/
    SKILL.md
    prompt.md
    validate.sh
  critique/
    SKILL.md
    prompt.md
    validate.sh
```

Skills are reusable across templates. A team can maintain a shared skill library and compose custom pipelines by referencing different skills in their template YAML.

### 5.3 Phase Configuration

Each phase in a template can declare:

```yaml
- name: implement
  harness: claude-code         # Which CLI to invoke
  model: opus                  # Model override (optional)
  skill: skills/implement      # Skill directory path
  max_turns: 30                # Max agent turns
  allowed_tools:               # Tool restrictions
    - Read
    - Write
    - Bash
  env:                         # Additional environment variables
    STRICT_MODE: "true"
  success: tests_pass          # Success criteria (reference to validate.sh)
  approval_gate: false         # Require human approval before next phase
  on_failure: retry            # retry | skip | escalate | halt
  retry_budget: 3              # Max retries for this phase
  quality_threshold: 0.7       # Minimum composite quality score
```

---

## 6. WorkItem System

### 6.1 Provider Plugin Interface

```typescript
interface WorkItemProvider {
  // Discovery
  fetchWorkItems(filter: WorkItemFilter): Promise<WorkItem[]>;
  watchWorkItems(callback: (event: WorkItemEvent) => void): void;

  // Lifecycle
  updateStatus(id: string, status: WorkItemStatus): Promise<void>;
  addComment(id: string, comment: string): Promise<void>;
  addLabel(id: string, label: string): Promise<void>;

  // Linking
  createPullRequest(workItem: WorkItem, options: PROptions): Promise<PR>;
  linkPullRequest(workItemId: string, prUrl: string): Promise<void>;
}
```

### 6.2 Normalized WorkItem

```typescript
interface WorkItem {
  id: string;                     // Provider-specific ID
  source: string;                 // "github" | "linear" | "local"
  title: string;
  description: string;
  status: WorkItemStatus;
  labels: string[];
  assignee?: string;
  priority?: "critical" | "high" | "medium" | "low";
  metadata: Record<string, any>;  // Provider-specific extras
}
```

### 6.3 Status Mapping

Each provider plugin maps its native statuses to MAW's internal status enum:

```
queued → planning → implementing → testing → reviewing → done → closed
```

For GitHub, this maps to issue labels: `maw:queued`, `maw:planning`, `maw:implementing`, etc.

---

## 7. Quality System

### 7.1 Quality Checks (Automated)

Quality checks are plugins that produce a numeric score (0.0 - 1.0) and a pass/fail verdict:

```typescript
interface QualityCheck {
  name: string;
  run(context: QualityContext): Promise<QualityResult>;
}

interface QualityResult {
  score: number;          // 0.0 - 1.0
  passed: boolean;
  details: string;        // Human-readable explanation
  findings: Finding[];    // Specific issues found
}
```

Built-in quality check plugins:

- `lint` — runs configured linter, score based on issue count
- `typecheck` — runs type checker, binary pass/fail
- `test` — runs test suite, score based on pass rate
- `coverage` — measures test coverage delta, score based on threshold
- `complexity` — measures cyclomatic complexity of changed files
- `architectural` — custom linter rules for dependency layers, module boundaries

### 7.2 LLM-as-Judge

After automated checks pass, an optional LLM judge phase runs a separate agent (potentially on a different model/harness) that reviews the output holistically:

```yaml
quality:
  llm_judge:
    enabled: true
    harness: codex            # Use a different harness for objectivity
    criteria:
      - code_clarity
      - naming_conventions
      - error_handling
      - design_patterns
      - documentation_quality
    threshold: 0.7
```

The judge produces a structured score per criterion and an overall quality score.

### 7.3 Composite Scoring

The final quality score for a phase is a weighted composite:

```yaml
quality:
  weights:
    lint: 0.15
    typecheck: 0.10
    test: 0.25
    coverage: 0.15
    complexity: 0.10
    architectural: 0.10
    llm_judge: 0.15
  minimum_threshold: 0.7
```

If the composite score falls below the threshold, the phase fails and triggers the configured failure behavior (retry, escalate, halt).

### 7.4 Trend Tracking

MAW tracks quality scores over time per project in `.maw/quality-history.json`. This enables:

- Alerting when a commit would lower the rolling average
- Dashboard visualizations of quality trends
- Per-harness quality comparison (is Claude producing better code than Codex for this repo?)

---

## 8. Harness Invocation

### 8.1 Execution Model

MAW invokes harnesses as subprocesses using official CLI flags. The default runtime is `subprocess` — clean, portable, and predictable. An optional `tmux` runtime plugin provides live visibility for power users.

#### Subprocess Runtime (Default)

```typescript
interface SubprocessInvocation {
  command: string;            // "claude" | "codex" | "aider"
  args: string[];             // CLI flags
  cwd: string;                // Worktree path
  env: Record<string, string>;// Resolved environment
  stdin?: string;             // Optional prompt via stdin
  timeout: number;            // Max execution time
}
```

Example invocations:

```bash
# Claude Code
claude -p "$(cat .maw/prompts/implement.md)" \
  --max-turns 30 \
  --allowedTools "Read,Write,Bash" \
  --output-format json \
  2>&1 | tee .maw/logs/session-{timestamp}.log

# Codex
codex --quiet \
  --prompt "$(cat .maw/prompts/review.md)" \
  --approval-mode full-auto \
  2>&1 | tee .maw/logs/session-{timestamp}.log

# Aider
aider --message "$(cat .maw/prompts/fix.md)" \
  --yes-always \
  --no-auto-commits \
  2>&1 | tee .maw/logs/session-{timestamp}.log
```

#### Tmux Runtime (Plugin, Opt-in)

For users who want live visibility:

```bash
tmux new-session -d -s "maw-{workflow-id}-{phase}" \
  "claude -p '...' --max-turns 30"
```

The orchestrator can attach to peek, inject follow-up prompts, or kill sessions.

### 8.2 Harness Plugin Interface

```typescript
interface HarnessPlugin {
  name: string;                         // "claude-code" | "codex" | "aider"
  binary: string;                       // CLI binary name
  buildArgs(config: ResolvedConfig): string[];
  buildPrompt(skill: Skill, context: PhaseContext): string;
  parseOutput(stdout: string): AgentOutput;
  supportsFlag(flag: string): boolean;
}
```

### 8.3 Skills and Repo Files

Skills are **additive** to repo-level agent files. The provider CLI natively loads the repo's `CLAUDE.md`, `AGENTS.md`, or equivalent. MAW's skills add task-specific instructions on top, passed as part of the prompt.

The orchestrator does not modify or manage repo-level agent files. It is the repo maintainer's responsibility to keep `CLAUDE.md` / `AGENTS.md` current and useful.

---

## 9. CLI Surface

### 9.1 Command Structure

Noun-verb pattern: `maw <noun> <verb> [options]`

```
maw init                            # Interactive wizard → template gallery → setup
maw init --template coding-pipeline # Skip wizard, use specific template

maw workflow run <workitem-id>      # Start a workflow for a specific work item
maw workflow run --all              # Process all queued work items
maw workflow list                   # List active workflows
maw workflow status <workflow-id>   # Show detailed status of a workflow
maw workflow pause <workflow-id>    # Pause a running workflow
maw workflow resume <workflow-id>   # Resume a paused workflow
maw workflow cancel <workflow-id>   # Cancel and clean up a workflow

maw agent status                    # Show all running agent sessions
maw agent logs <session-id>        # Stream logs from an agent session
maw agent kill <session-id>        # Kill a running agent session

maw config show                     # Show resolved config for current project
maw config validate                 # Validate config files
maw config show --level workflow    # Show config at a specific cascade level

maw dashboard                       # Launch web dashboard
maw status                          # Quick terminal status overview

maw template list                   # List available templates
maw template create                 # Create a new template interactively
maw template validate <path>        # Validate a template file

maw quality report                  # Show quality trends for current project
maw quality check                   # Run quality checks without a workflow
```

### 9.2 Bootstrapping: `maw init`

The `maw init` command is an interactive wizard that:

1. Asks for repo path (or detects current directory)
2. Asks for tracker provider (GitHub, Linear, local file)
3. Asks for preferred harness(es) and verifies CLI availability
4. Presents a template gallery:
   - `coding-pipeline` — full implementation with adversarial review
   - `documentation-generator` — generate/update docs from code
   - `refactoring-assistant` — refactor with test preservation
   - `test-writer` — generate tests for untested code
   - `bug-fixer` — triage, reproduce, fix, verify
5. Generates the config directory structure:

```
project-root/
  maw-project.yaml
  .maw/
    templates/
      coding-pipeline.yaml
    skills/
      describe/
        SKILL.md
        prompt.md
        validate.sh
      implement/
        ...
    state/          # Workflow state machines
    handoffs/       # Session handoff documents
    logs/           # Agent session logs
    worktrees/      # Git worktrees (gitignored)
  .gitignore        # Includes .maw/worktrees/, .maw/logs/
```

6. Optionally runs a demo workflow on a sample work item

---

## 10. Dashboard

### 10.1 Views

The dashboard is a local web application (Next.js) with three integrated views:

**Kanban Board** (primary): Columns for each workflow state (queued → planning → implementing → testing → reviewing → done). Each card shows the WorkItem title, assigned harness, current phase, quality score, and elapsed time. Clicking a card expands into the pipeline view for that workflow.

**Pipeline View** (per-workflow): Shows the workflow's internal phases as a horizontal pipeline with status indicators (green/yellow/red for passed/running/failed). Each phase node shows the agent session info, duration, quality score, and is expandable to show logs.

**Operations Console**: A terminal-like view with real-time aggregated logs from all active agents. Includes controls to pause/resume/kill sessions, re-trigger phases, and manually advance approval gates.

### 10.2 Dashboard Features

- Real-time updates via WebSocket from the orchestrator daemon
- Approval gate buttons (approve / reject / request changes)
- Quality trend charts per project and per harness
- Agent session peek (for tmux runtime: attach to live session in browser terminal)
- WorkItem detail panel with full history and linked PRs

---

## 11. Daemon Mode

### 11.1 Event Model

The daemon runs as a long-lived local process with an internal event bus. Event sources are plugins:

```
┌─────────────┐  ┌──────────────┐  ┌──────────────┐  ┌─────────────┐
│ File Watcher │  │   Webhook    │  │   Polling    │  │  CLI Trigger │
│ (local file) │  │  Receiver    │  │   Loop       │  │  (manual)    │
└──────┬──────┘  └──────┬───────┘  └──────┬───────┘  └──────┬──────┘
       │                │                  │                  │
       └────────────────┴──────────────────┴──────────────────┘
                                   │
                          ┌────────▼────────┐
                          │    EVENT BUS    │
                          └────────┬────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
              ┌─────▼─────┐ ┌─────▼─────┐ ┌─────▼─────┐
              │ Workflow   │ │ Notifier  │ │ Dashboard │
              │ Triggers   │ │ Plugins   │ │ WebSocket │
              └───────────┘ └───────────┘ └───────────┘
```

### 11.2 Running Modes

```bash
maw daemon start              # Start daemon in background
maw daemon stop               # Stop daemon
maw daemon status             # Show daemon health
maw daemon start --foreground # Run in foreground (for debugging)
```

The daemon exposes:
- HTTP endpoint for webhooks (configurable port)
- WebSocket for dashboard real-time updates
- Unix socket for CLI ↔ daemon communication

---

## 12. Secrets and Credentials

### 12.1 Environment-Based Cascade

Secrets follow the same cascade as configuration:

```
~/.maw/.env                   # Global (API keys, tokens)
./maw-project.env             # Project-level
```

### 12.2 Scoped Injection

At agent spawn time, the orchestrator injects only the credentials needed for that specific harness and phase. An agent running Claude Code gets `ANTHROPIC_API_KEY` but not `OPENAI_API_KEY`. Principle of least privilege by default.

```yaml
# maw-project.yaml
secrets:
  scoping: strict              # strict | permissive
  harness_map:
    claude-code:
      - ANTHROPIC_API_KEY
    codex:
      - OPENAI_API_KEY
    aider:
      - ANTHROPIC_API_KEY
      - OPENAI_API_KEY
  global:
    - GITHUB_TOKEN             # Available to all agents
```

---

## 13. Directory Structure

### 13.1 MAW Installation

```
~/.maw/
  config.yaml                  # Global config
  .env                         # Global secrets
  templates/                   # Shared template library
  skills/                      # Shared skill library
  plugins/                     # Installed plugins
```

### 13.2 Project Structure

```
project-root/
  maw-project.yaml             # Project config + workflow definitions
  maw-project.env              # Project secrets (gitignored)
  .maw/
    templates/                 # Project-specific templates
    skills/                    # Project-specific skills
    state/                     # Workflow state machines
      {workflow-id}.json
    handoffs/                  # Session handoff documents
      {workflow-id}/
        session-{timestamp}.md
    progress.log               # Append-only project history
    quality-history.json       # Quality score tracking
    logs/                      # Agent session logs (gitignored)
    worktrees/                 # Git worktrees (gitignored)
```

---

## 14. Technology Stack

- **Language**: TypeScript (Node.js)
- **CLI framework**: Commander.js + Ink (for interactive prompts)
- **Dashboard**: Next.js (local web server)
- **Event bus**: EventEmitter3 (in-process)
- **State persistence**: Flat JSON files (no database)
- **Git operations**: simple-git
- **Process management**: Node.js child_process (subprocess), tmux (plugin)
- **Package structure**: Monorepo with workspaces
  - `@maw/core` — types, config resolver, event bus, state machine
  - `@maw/cli` — CLI commands
  - `@maw/web` — Dashboard
  - `@maw/harness-*` — Harness plugins
  - `@maw/provider-*` — Provider plugins
  - `@maw/runtime-*` — Runtime plugins
  - `@maw/quality-*` — Quality check plugins
  - `@maw/notifier-*` — Notifier plugins

---

## 15. What MAW is NOT

- **Not an API wrapper**: MAW never calls AI provider APIs. It shells out to official CLIs.
- **Not a model router**: MAW doesn't pick the best model for a task dynamically. Harness assignment is explicit in the workflow template.
- **Not a CI/CD system**: MAW orchestrates agents locally. It can trigger CI/CD but doesn't replace it.
- **Not a code editor**: MAW doesn't modify code. Agents modify code through their CLI harnesses.
- **Not a prompt engineering tool**: MAW provides structure (skills, templates) but the quality of prompts is the user's responsibility.

## References 
- https://openai.com/index/harness-engineering/
- https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents 
- https://github.com/crewaiinc/crewai
- https://github.com/ComposioHQ/agent-orchestrator?tab=readme-ov-file

---

## 16. Roadmap

### Phase 1: Foundation
- [ ] Core orchestrator with config resolver and state machine
- [ ] Subprocess runtime (default)
- [ ] Claude Code harness plugin
- [ ] GitHub provider plugin
- [ ] Basic CLI (`maw init`, `maw workflow run`, `maw status`)
- [ ] Single template: `coding-pipeline`

### Phase 2: Multi-Harness
- [ ] Codex harness plugin
- [ ] Aider harness plugin
- [ ] Quality system (automated checks + composite scoring)
- [ ] Handoff documents and progress files

### Phase 3: Dashboard & Daemon
- [ ] Web dashboard (Kanban + Pipeline + Console)
- [ ] Daemon mode with event bus
- [ ] Webhook receiver for GitHub events
- [ ] Desktop notifications

### Phase 4: Ecosystem
- [ ] Linear provider plugin
- [ ] Local file provider plugin
- [ ] Tmux runtime plugin
- [ ] Template gallery with 5+ templates
- [ ] Shared skill library
- [ ] LLM-as-judge quality plugin
- [ ] Quality trend tracking and reporting

### Phase 5: Scale
- [ ] Concurrent workflow limits and scheduling
- [ ] Remote agent execution (SSH, cloud VMs)
- [ ] Plugin marketplace / registry
- [ ] Team collaboration features
