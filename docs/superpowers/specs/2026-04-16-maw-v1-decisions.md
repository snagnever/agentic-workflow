# MAW v1 — Simplification Decisions Log

**Date:** 2026-04-16
**Context:** Brainstorming session to simplify `PROJECT.md` (v0.1) for a shippable v1.

Each decision presents the three options considered, the recommendation with reasoning, and the choice made.

---

## Decision 1 — Harness Support

**Question:** How many harnesses should v1 support?

| Option | Description |
|---|---|
| A | Single harness (Claude Code only), no plugin interface |
| B | **Two harnesses (Claude Code + Codex) with a thin adapter interface** ← chosen |
| C | Full plugin system from day one (Claude Code + Codex + Aider stub) |

**Reasoning:** Two implementations force an honest abstraction without building plugin discovery/registration. Enough to prove multi-harness orchestration works; still small enough to ship.

---

## Decision 2 — Dashboard

**Question:** How should the dashboard work in v1?

| Option | Description |
|---|---|
| A | No dashboard; terminal-only (`maw status`, log files) |
| B | Minimal TUI via Ink |
| C | **Lightweight web dashboard (single page, polling)** ← chosen |

**Reasoning:** User wants visual supervision even in v1. Single page with polling keeps the web surface minimal while providing real monitoring value.

---

## Decision 3 — Config Cascade

**Question:** How much of the config cascade should v1 support?

| Option | Description |
|---|---|
| A | Single level, project only |
| B | **Two levels (Global + Project) with simple override** ← chosen |
| C | Full 4-level cascade with merge strategies |

**Reasoning:** Global config is useful from day one (harness preferences, secret scoping). Full cascade with per-key merge strategies is premature — inline phase overrides cover 90% of cases.

---

## Decision 4 — Quality System

**Question:** What should the quality system look like in v1?

| Option | Description |
|---|---|
| A | **Binary pass/fail validate scripts only** ← chosen (primary mechanism) |
| B | Script-based checks with simple JSON scoring |
| C | **Automated checks + LLM-as-judge, no trend tracking** ← chosen (as template phase) |

**Reasoning:** User chose A+C. Reconciliation: `validate.sh` is the primary quality gate (binary pass/fail). LLM-as-judge is available as an optional phase type in the template — it's just another agent session that produces a pass/fail verdict. No composite scoring framework, no weights, no trend tracking.

---

## Decision 5 — Daemon / Event System

**Question:** How should the daemon/event system work in v1?

| Option | Description |
|---|---|
| A | No daemon; CLI-driven foreground only |
| B | Simple long-lived process, filesystem-based communication |
| C | **Full daemon with in-process event bus** ← chosen |

**Reasoning:** User is betting on the event bus as a coordination backbone. EventEmitter3 in-process keeps it simple while providing typed pub/sub for all components. Webhook receiver is deferred (polling is enough for v1).

---

## Decision 6 — WorkItem Intake

**Question:** How should WorkItem intake work in v1?

| Option | Description |
|---|---|
| A | Local file only |
| B | **Local file + GitHub Issues with a thin adapter** ← chosen |
| C | Full provider plugin interface, ship with GitHub |

**Reasoning:** Local file gives zero-setup demos. GitHub Issues is the real-world case. Two implementations force the interface to be honest; no plugin discovery ceremony.

---

## Decision 7 — State Management

**Question:** How should state management and continuity work in v1?

| Option | Description |
|---|---|
| A | State machine only |
| B | **State machine + handoff documents, no progress file** ← chosen |
| C | All three layers as spec'd |

**Reasoning:** State machine is non-negotiable. Handoff documents are the key mechanism for clean context across sessions (MAW's core value prop). Cross-workflow progress file adds value only when workflows share history — they're independent by design.

---

## Decision 8 — Template System

**Question:** How should the template/skill system work in v1?

| Option | Description |
|---|---|
| A | Hardcoded pipeline, configurable per-phase |
| B | **YAML templates with linear phases and simple loops** ← chosen |
| C | Full template system with loops, conditionals, skip transitions, retry budgets, quality thresholds |

**Reasoning:** Templates-as-YAML is what makes MAW extensible. Linear + loops covers the full `coding-pipeline` use case and most other real templates. Conditional branching can be added when a real use case demands it.

---

## Decision 9 — Git Isolation

**Question:** How should git isolation work in v1?

| Option | Description |
|---|---|
| A | No isolation, branch-only |
| B | **Git worktrees as spec'd** ← chosen |
| C | Worktrees + container isolation |

**Reasoning:** User chose B with C as an optional future extension. Worktrees are what enable concurrent workflows — the "multi" in MAW. Container isolation is designed as a future `isolation: container` flag but not built in v1.

---

## Decision 10 — Secrets

**Question:** How should secrets and credential scoping work in v1?

| Option | Description |
|---|---|
| A | No secret management, rely on shell environment |
| B | **Dotenv files with scoped injection** ← chosen |
| C | Full secret management with vault integration |

**Reasoning:** Shell-only leaks all API keys to all agents. Scoped injection is small code (env var filter before spawn) and a genuine security improvement. Vault integration is enterprise complexity no early adopter needs.

---

## Summary Table

| # | Topic | Choice |
|---|---|---|
| 1 | Harnesses | Two (Claude Code + Codex) with thin adapter |
| 2 | Dashboard | Lightweight web, single page, polling |
| 3 | Config cascade | Two levels (Global + Project), simple override |
| 4 | Quality system | Validate scripts + LLM-as-judge as a phase |
| 5 | Daemon / events | Full daemon with EventEmitter3 event bus |
| 6 | WorkItem intake | Local file + GitHub Issues, two implementations |
| 7 | State management | State machine + handoff documents, no progress file |
| 8 | Templates | YAML with linear phases + simple loops |
| 9 | Git isolation | Worktrees (containers reserved as optional future extension) |
| 10 | Secrets | Dotenv files with scoped harness injection |

---

## Delivery Approach

**Chosen:** Vertical Slice — build the full pipeline end-to-end for a single template first, with every layer narrow but complete.

**Rejected alternatives:**
- *Core First, Surfaces Later:* risks a "perfect" core that doesn't fit the daemon and dashboard once added.
- *Event Bus as Spine:* front-loads plumbing before any workflow can run end-to-end.

**Reasoning:** The event bus (chosen in Decision 5) is the riskiest architectural bet. A vertical slice validates it end-to-end with real execution, not in isolation. Integration problems live at the seams; a vertical slice exposes them early.
