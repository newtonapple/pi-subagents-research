# Pi Subagents Extensions — Overview

This document maps all pi extensions in this repository that implement or integrate with **pi subagents** (the ability to spawn child Pi processes for delegated work). Extensions are categorized by whether they **implement** a subagent runtime or **integrate with** existing subagent systems.

---

## Extensions That IMPLEMENT Subagent Functionality

These extensions provide their own subagent tool, spawn mechanism, and/or subagent lifecycle management.

### 1. edxeth-pi-subagents (Standalone)

| Field | Value |
|---|---|
| **Location** | `./edxeth-pi-subagents` |
| **Package** | `pi-subagents` v2.1.1 |
| **GitHub** | [edxeth/pi-subagents](https://github.com/edxeth/pi-subagents) |
| **Author** | edxeth |
| **Type** | Standalone (single extension) |

A highly curated multi-agent framework for Pi. Began as a fork of `HazAT/pi-interactive-subagents`, then grew into a major refactor. Supports:

- **Named agents** with launch policies (interactive/background, async/sync)
- **Interactive panes** via cmux, tmux, zellij, WezTerm
- **Background workers** (headless `pi -p` child processes)
- **Async parallelism** — parent can fire and forget
- **Child-to-parent communication**
- **Forked context** — children can inherit parent context
- **TUI widget** for monitoring subagents
- **Orchestrator mode** — parent session restricted to only delegation tools
- **Blocking agents** — parent waits for child completion

**Install:** `pi install git:github.com/edxeth/pi-subagents`

---

### 2. nicobailon-pi-subagents (Standalone)

| Field | Value |
|---|---|
| **Location** | `./nicobailon-pi-subagents` |
| **Package** | `pi-subagents` v0.26.0 |
| **GitHub** | [nicobailon/pi-subagents](https://github.com/nicobailon/pi-subagents) |
| **Author** | Nico Bailon |
| **Type** | Standalone (single extension) |

Delegation-focused subagent extension. Designed for plain-language subagent use without needing to create agent files or learn slash commands. Supports:

- **Reviewer** — code review agent
- **Oracle** — second opinions and planning critique
- **Scout** — codebase exploration
- **Worker** — implementation agent
- **Planner** — plan creation agent
- **Parallel execution** — run multiple subagents concurrently
- **Review loops** — iterative review-until-clean cycles
- **Foreground/background** modes
- **Chained subagents** — pipe output from one subagent to another
- **Saved workflows** — reusable multi-agent workflows
- **TUI clarification** for interactive decision-making

**Install:** `pi install npm:pi-subagents`

---

### 3. tintinweb-pi-subagents (Standalone)

| Field | Value |
|---|---|
| **Location** | `./tintinweb-pi-subagents` |
| **Package** | `@tintinweb/pi-subagents` v0.8.0 |
| **GitHub** | [tintinweb/pi-subagents](https://github.com/tintinweb/pi-subagents) |
| **Author** | tintinweb |
| **Type** | Standalone (single extension) |

Claude Code-style autonomous subagents for Pi. Most feature-rich standalone subagent extension. Features include:

- **Claude Code look & feel** — `Agent`, `get_subagent_result`, `steer_subagent` tools
- **Parallel background agents** with configurable concurrency (default 4) and group join
- **Live widget UI** — animated spinners, tool activity, token counts, colored status
- **Conversation viewer** — `/agents` overlay to see full agent conversations
- **Custom agent types** — define in `.pi/agents/<name>.md` with YAML frontmatter (model, thinking, tools, system prompt)
- **Mid-run steering** — inject messages into running agents
- **Session resume** — pick up completed agents preserving context
- **Graceful turn limits** — "wrap up" warning before hard abort
- **Case-insensitive agent types** + fuzzy model selection
- **Context inheritance** — optionally fork parent conversation into child
- **Persistent agent memory** — project, local, user scopes
- **Git worktree isolation** — agents run in isolated repo copies
- **Skill preloading** — inject named skills into agent system prompts
- **Tool denylist** — block specific tools per agent
- **Scheduled subagents** — cron, interval, one-shot scheduling
- **Event bus** — lifecycle events (`subagents:created`, `started`, `completed`, `failed`, `steered`, `compacted`)
- **Cross-extension RPC** — other extensions can spawn/stop subagents via event bus
- **Model scope enforcement** — validate model choices against enable list

**Install:** `pi install npm:@tintinweb/pi-subagents`

---

### 4. pi-coordination (Standalone)

| Field | Value |
|---|---|
| **Location** | `./pi-coordination` |
| **Package** | (unnamed, local) |
| **GitHub** | [nicobailon/pi-coordination](https://github.com/nicobailon/pi-coordination) |
| **Author** | badlogic |
| **Type** | Standalone (single extension) |

Multi-agent coordination with parallel task execution, dependency graphs, and review cycles. Contains a full subagent runner in `subagent/` directory. Features:

- **Two-track architecture** — `plan` tool (design) + `coordinate` tool (execute)
- **Subagent runner** — spawns isolated pi child processes (`subagent/runner.ts`, `subagent/sdk-runner.ts`)
- **Task graph** — dependencies, not sequence; independent tasks run in parallel
- **Parallel workers** — N workers for concurrent task execution
- **Contracts** — cross-worker coordination for shared types/APIs
- **File reservations** — prevent conflicts on shared files
- **Review cycles** — dedicated quality gate after workers complete
- **Supervisor loop** — monitors workers for inactivity, sends nudges, restarts stuck workers
- **Discovered tasks** — workers can add new tasks during implementation
- **A2A messaging** — agent-to-agent communication with read tracking
- **Cost controls** — configurable cost limit with graceful shutdown
- **Async mode** — fire-and-forget coordination with completion notifications
- **Coordination dashboard** — `/jobs` command for monitoring

**Predefined agents:** `coordinator`, `planner`, `reviewer`, `scout`, `worker` (in `./agents/`)

---

### 5. pi-crew (Standalone)

| Field | Value |
|---|---|
| **Location** | `./pi-crew` |
| **Package** | `pi-crew` v0.5.5 |
| **GitHub** | [baphuongna/pi-crew](https://github.com/baphuongna/pi-crew) |
| **Author** | baphuongna |
| **Type** | Standalone (single extension) |

Coordinate AI agent teams inside Pi. Has a full subagent management system:

- **Subagent manager** (`src/runtime/subagent-manager.ts`) — spawns, tracks, and manages subagents
- **Child Pi workers** (`src/runtime/child-pi.ts`) — each task spawns a separate Pi process
- **Subagent tools** (`src/extension/registration/subagent-tools.ts`) — registers subagent-related tools
- **Subagent helpers** (`src/extension/registration/subagent-helpers.ts`)
- **Live subagents** (`src/subagents/live/`) — interactive subagent support
- **Async subagent entry** (`src/subagents/async-entry.ts`)
- **Subagent manager** (`src/subagents/manager.ts`)
- **Subagent spawn** (`src/subagents/spawn.ts`)
- One `team` tool for routing, planning, execution, review, and cleanup
- Adaptive planning — planner agent decides subagent fanout
- Durable state — manifest, tasks, events, artifacts persisted to disk
- Parallel execution with configurable concurrency
- Worktree isolation per task
- Rich UI — live widget, dashboard, progress tracking
- Observability — metrics, Prometheus/OTLP exporters
- Import/export of run bundles

**Install:** `pi install npm:pi-crew`

---

### 6. pi-agent-flow (Standalone)

| Field | Value |
|---|---|
| **Location** | `./pi-agent-flow` |
| **Package** | `pi-agent-flow` v2.2.27 |
| **GitHub** | [tuanhung303/pi-agent-flow](https://github.com/tuanhung303/pi-agent-flow) |
| **Author** | tuanhung303 |
| **Type** | Standalone (single extension) |

Flow-state transition system for Pi that forks tasks into isolated child processes. Core subagent implementation:

- **Flow runner** (`src/flow/runner.ts`) — spawns isolated pi processes for each flow
- **Spawn utils** (`src/flow/spawn-utils.ts`) — temp file and spawn helpers
- **Process lifecycle** (`src/flow/process-lifecycle.ts`)
- **Flow continuation** (`src/flow/continuation.ts`)
- **Supports modes:** `scout`, `audit`, `implement`, `review`, `trace`
- Parallel flow execution — batch multiple flows concurrently
- Context isolation — each flow gets only the context it needs
- Structured results back to parent
- TUI rendering for flow progress

**Install:** `pi install npm:pi-agent-flow`

---

### 7. pi-mono — Official Subagent Example (Monorepo)

| Field | Value |
|---|---|
| **Location** | `./pi-mono/packages/coding-agent/examples/extensions/subagent` |
| **Package** | Part of `pi-monorepo` (official Earendil Works) |
| **GitHub** | [badlogic/pi-mono](https://github.com/badlogic/pi-mono) (monorepo, under `packages/coding-agent/examples/extensions/subagent/`) |
| **Author** | Earendil Works |
| **Type** | Monorepo package (example extension) |

The **official reference implementation** of a subagent extension for Pi, maintained by the Pi core team. Located inside the pi-mono monorepo:

- Full subagent tool with `single`, `parallel`, and `chain` modes
- Agent discovery from user (`~/.pi/agent/agents/`) and project (`.pi/agents/`) directories
- JSON-mode Pi child processes for structured output
- Parallel execution with configurable concurrency (max 4)
- Chain execution with `{previous}` placeholder for sequential pipelines
- TUI rendering with usage stats, tool call previews, expanded/collapsed views
- Confirmation prompt for project-local agents
- Rich render output: markdown, token counts, cost, tool call tracking

This is the most **lightweight and canonical** subagent implementation, serving as both a reference and a practical extension.

**Usage:** `pi -e ./path/to/subagent/index.ts`

---

### 8. pi-peer (Standalone)

| Field | Value |
|---|---|
| **Location** | `./pi-peer` |
| **Package** | `@cryptolibertus/pi-peer` v0.24.0 |
| **GitHub** | [CryptoLibertus/pi-peer](https://github.com/CryptoLibertus/pi-peer) |
| **Author** | cryptolibertus |
| **Type** | Standalone (single extension) |

Local Pi-to-Pi collaboration with subagent support:

- **Peer subagents** (`src/peers/subagents.mjs`) — spawn subagent runs across peer sessions
- **Subagent run management** — start, cancel, complete, format results, track progress
- **Subagent provider resolution** — map peer types to subagent providers
- Peer discovery, task dispatch, goal board, hive/swarm coordination
- `/peer spawn` creates managed child peer processes
- Worktree isolation hints for implementation peers
- Control ledger for durable subagent tracking

**Install:** `pi install npm:@cryptolibertus/pi-peer`

---

### 9. pi-interactive-shell (Standalone)

| Field | Value |
|---|---|
| **Location** | `./pi-interactive-shell` |
| **Package** | `pi-interactive-shell` v0.13.0 |
| **GitHub** | [nicobailon/pi-interactive-shell](https://github.com/nicobailon/pi-interactive-shell) |
| **Author** | Nico Bailon |
| **Type** | Standalone (single extension) |

While primarily an interactive CLI overlay tool, pi-interactive-shell has a **dispatch mode** specifically designed for delegating tasks to subagents:

- **Dispatch mode** — fire-and-forget task delegation to subagents (e.g., `interactive_shell({ spawn: { agent: "codex" }, mode: "dispatch" })`)
- Agent controls subprocess while user watches
- Dispatch provides `triggerTurn` notification when subagent completes
- Monitor mode for watchers, logs, and state checks
- Runtime coordinator for managing spawned sessions

**Install:** `pi install npm:pi-interactive-shell`

---

### 10. pi-boomerang (Standalone)

| Field | Value |
|---|---|
| **Location** | `./pi-boomerang` |
| **Package** | `pi-boomerang` v0.6.6 |
| **GitHub** | [nicobailon/pi-boomerang](https://github.com/nicobailon/pi-boomerang) |
| **Author** | Nico Bailon |
| **Type** | Standalone (single extension) |

Token-efficient autonomous task execution with context summarization. Uses a subagent-like pattern:

- `/boomerang <task>` spawns an autonomous execution session
- Results are collapsed into a compact summary for context efficiency
- Session tree preserves full history for navigation
- Works with prompt templates and chains

This is more of an "autonomous task agent" than a general-purpose subagent framework, but implements the same spawn-execute-summarize pattern.

**Install:** `pi install npm:pi-boomerang`

---

### 11. coctostan-pi-superpowers-plus (Standalone)

| Field | Value |
|---|---|
| **Location** | `./coctostan-pi-superpowers-plus` |
| **Package** | `pi-superpowers-plus` v0.4.1 |
| **GitHub** | [coctostan/pi-superpowers-plus](https://github.com/coctostan/pi-superpowers-plus) |
| **Author** | coctostan |
| **Type** | Standalone (single extension + skills) |

The enhanced version of pi-superpowers that adds an actual subagent extension alongside workflow enforcement monitors. Provides three extensions:

- **Subagent extension** (`extensions/subagent/index.ts`) — spawns isolated pi processes for task delegation. Supports single, parallel, and chain modes with agent discovery from user and project directories. Features inactivity timeout (120s default), absolute timeout, abort signal propagation, and configurable concurrency via semaphore.
- **Workflow Monitor** (`extensions/workflow-monitor.ts`) — observes tool calls/results and enforces TDD discipline, verification gating on git commands, debug escalation, branch safety reminders, and workflow phase tracking.
- **Plan Tracker** (`extensions/plan-tracker.ts`) — TUI-based task list with progress tracking.

Supports 12 workflow skills: brainstorming, writing-plans, executing-plans, subagent-driven-development, test-driven-development, systematic-debugging, verification-before-completion, requesting-code-review, receiving-code-review, dispatching-parallel-agents, using-git-worktrees, finishing-a-development-branch.

**Note:** The base `pi-superpowers` (`./coctostan-pi-superpowers`) does NOT include a subagent tool — it only provides skills. Upgrade to `pi-superpowers-plus` for active enforcement and subagent dispatch.

**Install:** `pi install npm:pi-superpowers-plus`

---

### 12. pi-superagents — @teelicht/pi-superagents (Standalone)

| Field | Value |
|---|---|
| **Location** | `./pi-superagents` |
| **Package** | `@teelicht/pi-superagents` v0.9.1 |
| **GitHub** | [teelicht/pi-superagents](https://github.com/teelicht/pi-superagents) |
| **Author** | Thomas Lichtenecker (teelicht) |
| **Type** | Standalone (single extension) |

Superpowers workflow implementation using subagents. Originated as a fork of nicobailon-pi-subagents, now heavily customized. Features:

- **Superpowers workflow** — recon → research → implementation → review → debug, driven by 9 bundled agents (`sp-brainstorm`, `sp-plan`, `sp-implement`, `sp-recon`, `sp-research`, `sp-implementer`, `sp-code-review`, `sp-debug`, `sp-spec-review`)
- **Slash commands:** `/sp-brainstorm`, `/sp-plan`, `/sp-implement`, `/subagents-status`, `/sp-settings`
- **Subagent executor** (`src/execution/subagent-executor.ts`) — full child process management with child-runner, parallel utils, run history, result delivery
- **Model tiers** — abstract model selection (cheap, balanced, max) with configurable models and thinking levels per tier. `/sp-settings` TUI for model picker with type-to-search
- **Plannotator integration** — optional event bridge for browser-based spec/plan review and approval
- **Worktree isolation** — opt-in git worktrees for parallel task safety
- **Run history** — persisted at `~/.pi/agent/run-history.jsonl` for `/subagents-status` overlay
- **Subagent status overlay** (`src/ui/subagents-status.ts`) — auto-refreshing component showing active and recent runs with model, thinking, skills, and duration details
- **Settings overlay** (`src/ui/sp-settings.ts`) — interactive settings with toggles for Plannotator, subagents, TDD, model tiers, worktrees
- **Lifecycle sidecars** — child agents report completion or parent-help requests via `.exit` sidecar files
- **Skill injection** — publish/resolve execution skills into child subagents
- **Entrypoint lifecycle skills** — Root lifecycle skills (verification, review-feedback, branch finishing) injected via entrypoint agent frontmatter
- **Conservative synchronous execution** — no async/blocking user-facing switches; internal lifecycle tools for child-parent communication

**Install:** `pi install npm:@teelicht/pi-superagents`

---

### 13. PanCodeInventory pi-superpower (Standalone)

| Field | Value |
|---|---|
| **Location** | `./PanCodeInventory-pi-superpower` |
| **Package** | `@harrypan-12138/pi-superpower` v1.0.0 |
| **GitHub** | [PanCodeInventory/pi-superpower](https://github.com/PanCodeInventory/pi-superpower) |
| **Author** | PanChongshi |
| **Type** | Standalone (single extension) |

Superpowers workflow extension with 8 specialized subagent tools and 15 methodology skills. Uses a `/super` toggle to enable/disable the entire superpowers mode.

**8 Specialized Subagent Tools:**

| Tool | Agent | Purpose |
|------|-------|---------|
| `super_scout` | scout | Explore codebase structure, find relevant files and dependencies |
| `super_librarian` | librarian | Research external docs, APIs, libraries |
| `super_think` | thinker | Brainstorm approaches, evaluate architecture decisions |
| `super_plan` | planner | Create step-by-step implementation plans from scout findings |
| `super_implement` | worker | Execute plans — write code, run tests, self-review |
| `super_review` | reviewer | Code quality + security analysis |
| `super_debug` | debugger | Systematic debugging — reproduce, trace, fix, verify |
| `super_parallel` | parallel | Dispatch multiple subagents concurrently |

**Key features:**
- `/super` toggle — enables/disables Super mode which activates all 8 subagent tools and methodology enforcement
- Runner (`runner.ts`) — core spawner for pi child processes with JSON mode, streaming output, usage tracking
- Agent discovery (`agents.ts`) — from bundled, user (`~/.pi/agent/agents/`), and project (`.pi/agents/`) directories; 7 bundled agent files
- Enforcement system (`enforcement.ts`) — injected system prompt enforcing the superpowers workflow (Scout → Think → Plan → Implement → Review → Debug)
- 15 methodology skills covering the full development lifecycle
- Rich TUI rendering — markdown output, tool call tracking, token/cost display, expanded/collapsed views
- Workflow decision matrix — forces correct tool selection based on task type

**Install:** `pi install npm:@harrypan-12138/pi-superpower`

---

## Extensions That INTEGRATE With Subagents (Not Implementors)

These extensions do **not** provide their own subagent spawning mechanism, but integrate with or instrument existing subagent systems.

### 14. rpiv-mono / rpiv-telemetry (Monorepo)

| Field | Value |
|---|---|
| **Location** | `./rpiv-mono/packages/rpiv-telemetry` |
| **Package** | Part of `rpiv-mono` monorepo |
| **GitHub** | [juicesharp/rpiv-mono](https://github.com/juicesharp/rpiv-mono) |
| **Author** | juicesharp |

Provides **subagent instrumentation** for telemetry and observability. Instruments the pi-subagents event bus:

- `instrumentation/subagent-handlers.ts` — handles subagent lifecycle events (`created`, `started`, `completed`, `failed`, `steered`, `compacted`)
- `providers/mlflow/pi-subagents-tool-bridge.ts` — bridges subagent events to MLflow
- `providers/mlflow/subagent-spans.ts` — subagent tracing spans
- `types/events.ts` — subagent event type definitions
- This is a **monitoring/observability layer** for subagents, not a subagent runtime

**Related rpiv-mono packages:** `rpiv-advisor` provides a "second opinion" pattern (model asks another model for review) but does not implement subagent spawning.

---

### 15. pi-intercom (Standalone)

| Field | Value |
|---|---|
| **Location** | `./pi-intercom` |
| **Package** | `pi-intercom` v0.6.0 |
| **GitHub** | [nicobailon/pi-intercom](https://github.com/nicobailon/pi-intercom) |
| **Author** | Nico Bailon |

1:1 messaging between Pi sessions. Integrates with nicobailon-pi-subagents:

- Child agents get a `contact_supervisor` tool when pi-subagents supplies bridge metadata
- Supports `reason: "need_decision"` (blocking), `"interview_request"` (structured answers), `"progress_update"` (notifications)
- Provides inter-process communication infrastructure that subagents can use

---

### 16. pi-hermes-memory (Standalone)

| Field | Value |
|---|---|
| **Location** | `./pi-hermes-memory` |
| **Package** | `pi-hermes-memory` v0.7.14 |
| **GitHub** | [chandra447/pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory) |
| **Author** | (community) |

Persistent memory and session search for Pi. References subagents in its PLAN.md but does **not** implement or require subagent functionality. It's a memory system that can be used alongside subagents.

---

### 17. MattDevy pi-extensions (Monorepo)

| Field | Value |
|---|---|
| **Location** | `./MattDevy-pi-extensions/packages/` |
| **GitHub** | [MattDevy/pi-extensions](https://github.com/MattDevy/pi-extensions) |
| **Author** | MattDevy |
| **Type** | Monorepo (6 packages) |

A collection of pi extensions that **reference subagents** in their documentation and design but **do not implement** subagent spawning. They may use subagent tools provided by other extensions:

- **pi-blueprint** — multi-session construction plans with dependency tracking
- **pi-code-review** — automated code review after file edits
- **pi-compass** — codebase maps and interactive code tours
- **pi-continuous-learning** — observes sessions, distills patterns into reusable instincts
- **pi-red-green** — TDD discipline enforcement (red-green-refactor)
- **pi-simplify** — reviews recently changed code for clarity

All packages in this monorepo reference subagents in their specs/docs but use `child_process.execSync` at most (for verification), not a full subagent spawn mechanism.

---

### 17. coctostan-pi-superpowers (Standalone)

| Field | Value |
|---|---|
| **Location** | `./coctostan-pi-superpowers` |
| **Package** | `pi-superpowers` v0.2.0 |
| **GitHub** | [coctostan/pi-superpowers](https://github.com/coctostan/pi-superpowers) |
| **Author** | coctostan |
| **Type** | Standalone (skills only) |

The base version of pi-superpowers. Provides **12 workflow skills** (brainstorming, TDD, debugging, code review, etc.) and a `plan_tracker` TUI extension — but **does not include a subagent tool**. Skills are designed to work with or without subagents; when a subagent extension is installed separately, the skills can dispatch work to subagents.

Key distinction from `pi-superpowers-plus`: no runtime enforcement, no subagent extension, no workflow monitor. Pure skill guidance.

**Install:** `pi install git:github.com/coctostan/pi-superpowers`

---

### 18. pi-superpowers-adapter (Standalone)

| Field | Value |
|---|---|
| **Location** | `./pi-superpowers-adapter` |
| **Package** | `@tarmo-randma/pi-superpowers-adapter` v0.1.3 |
| **GitHub** | [tarmo-randma/pi-superpowers-adapter](https://github.com/tarmo-randma/pi-superpowers-adapter) |
| **Author** | tarmo-randma |
| **Type** | Standalone (skills adapter) |

Minimal adapter for the upstream [obra/superpowers](https://github.com/obra/superpowers) skills. Pulls the upstream Superpowers v5.1.0 skills directly (not forked/copied) and exposes them as Pi skills. Does **not** provide or replace a subagent extension.

Features:
- Loads upstream `obra/superpowers` skills as Pi-compatible skills
- Provides optional model tier config (`cheap`, `default`, `heavy` → model IDs and reasoning levels)
- Registers a `skill` tool for invoking superpowers skills
- Adds Pi startup guidance text explaining how Superpowers maps to Pi tools

This is a pure integration adapter — it makes existing upstream skills available without adding new subagent capabilities.

**Install:** `pi install npm:@tarmo-randma/pi-superpowers-adapter`

---

## Extensions NOT Related to Subagents

These extensions do not implement or integrate with subagents:

| Extension | Location | Purpose |
|---|---|---|
| **fff** | `./fff/packages/pi-fff` | Fuzzy file and content search (FFF-powered) |
| **glimpse** | `./glimpse` | Native micro-UI for scripts and agents (WebView windows) |
| **pi-markdown-preview** | `./pi-markdown-preview` | Rendered markdown + LaTeX preview |
| **pi-memory** | `./pi-memory` | Persistent memory for pi (learns preferences) |
| **pi-powerline-footer** | `./pi-powerline-footer` | Powerline-style status bar UI |
| **pi-custom-compaction** | `./pi-custom-compaction` | Custom context compaction policies |
| **pi-web-access** | `./pi-web-access` | Web search, URL fetching, YouTube/github extraction |
| **agent-smart-fetch** | `./agent-smart-fetch/packages/pi-smart-fetch` | Smart web fetching extension |

---

## Summary Table

| Extension | Type | Has Own Subagent Runtime? | Subagent Tool? | Key Strength |
|---|---|---|---|---|
| **edxeth-pi-subagents** | Standalone | ✅ Yes | ✅ | Orchestrator mode, TUI widget, async parallelism |
| **nicobailon-pi-subagents** | Standalone | ✅ Yes | ✅ | Plain-language delegation, reviewer/oracle/scout, saved workflows |
| **tintinweb-pi-subagents** | Standalone | ✅ Yes | ✅ | Most features: steering, scheduling, agent types, RPC, worktrees |
| **pi-coordination** | Standalone | ✅ Yes | ✅ (plan/coordinate) | Task graphs, parallel workers, review cycles, A2A messaging |
| **pi-crew** | Standalone | ✅ Yes | ✅ (team) | Full team orchestration, durable state, worktree isolation |
| **pi-agent-flow** | Standalone | ✅ Yes | ✅ (flow) | Flow-based context isolation, structured results |
| **pi-mono (example)** | Monorepo | ✅ Yes | ✅ | Official reference, lightweight, single/parallel/chain |
| **pi-peer** | Standalone | ✅ Yes | ✅ (peer_send) | Peer-to-peer subagent spawning, goal board coordination |
| **pi-interactive-shell** | Standalone | ⚠️ Dispatch mode | ⚠️ | Interactive CLI overlays with subagent dispatch |
| **pi-boomerang** | Standalone | ⚠️ Autonomous tasks | ⚠️ | Token-efficient autonomous execution with summarization |
| **coctostan-pi-superpowers-plus** | Standalone | ✅ Yes | ✅ | Workflow enforcement + subagent + plan tracker (all-in-one) |
| **pi-superagents (teelicht)** | Standalone | ✅ Yes | ✅ | Plannotator integration, model tiers, status/settings overlay |
| **PanCodeInventory pi-superpower** | Standalone | ✅ Yes | ✅ (8x super_* tools) | 8 specialized agents + `/super` toggle + enforcement system |
| **rpiv-telemetry** | Monorepo | ❌ Integrates | ❌ | Subagent observability / MLflow tracing |
| **pi-intercom** | Standalone | ❌ Integrates | ❌ | Child-to-parent messaging bridge |
| **pi-hermes-memory** | Standalone | ❌ References only | ❌ | Persistent memory for pi (not subagent-specific) |
| **MattDevy packages** | Monorepo | ❌ References only | ❌ | Code review, blueprint, TDD, etc. (use subagents via other extensions) |
| **coctostan-pi-superpowers** | Standalone | ❌ Skills only | ❌ | Workflow skills only — no subagent runtime |
| **pi-superpowers-adapter** | Standalone | ❌ Skills adapter | ❌ | Upstream Superpowers skills adapter — no subagent runtime |

✅ = Full implementation  ⚠️ = Partial / related  ❌ = Not an implementor

---

## Common Features & Architectural Patterns

Below is a comprehensive enumeration of all unique features found across the subagent-implementing extensions, organized into architectural categories, followed by a feature matrix and analysis of what is most and least common.

### Architectural Pattern Families

#### A. Spawn Models

How subagents are created and managed:

| Pattern | Description | Who Uses It |
|---|---|---|
| **Single spawn** | One child agent for one task | All implementors |
| **Parallel spawn** | Multiple children run concurrently; parent collects all results | edxeth, nicobailon, tintinweb, pi-coordination, pi-crew, pi-agent-flow, pi-mono, pi-peer, pi-superpowers-plus, pi-superagents, PanCodeInventory |
| **Chain spawn** | Sequential execution; each child receives the previous child's output | edxeth, nicobailon, tintinweb, pi-mono, pi-peer, pi-superpowers-plus, pi-superagents |
| **Background spawn** | Fire-and-forget; results arrive via notification | All implementors |
| **Foreground / interactive spawn** | Child runs in a visible pane; parent blocks | edxeth, nicobailon, tintinweb, pi-crew, pi-interactive-shell |
| **Peer-to-peer spawn** | Subagents are separate Pi sessions on the same machine that discover each other | pi-peer |
| **Dispatch spawn** | CLI execution delegated to a subagent process with triggerTurn notification | pi-interactive-shell |
| **Orchestrator spawn** | Parent is restricted to only delegation tools (cannot execute directly) | edxeth |

#### B. Agent Definition & Discovery

How agents are defined, discovered, and configured:

| Pattern | Description | Who Uses It |
|---|---|---|
| **Markdown agent files** | Agents defined as `.md` files with YAML frontmatter | edxeth, tintinweb, pi-mono, pi-crew, pi-superagents, PanCodeInventory |
| **Agent discovery** | Auto-discovery from `~/.pi/agent/agents/` and `.pi/agents/` directories | edxeth, tintinweb, pi-mono, pi-crew, pi-coordination, pi-superpowers-plus, pi-superagents, PanCodeInventory |
| **Builtin agent types** | Pre-defined agents (scout, reviewer, planner, worker, etc.) | nicobailon, tintinweb, pi-coordination, pi-crew, pi-agent-flow, pi-mono, pi-superagents, PanCodeInventory |
| **Custom agent types** | Users define their own agent types with custom prompts/tools/models | edxeth, nicobailon, tintinweb, pi-crew, pi-mono, pi-superagents, PanCodeInventory |
| **Model selection per agent** | Pin a specific model to an agent type | edxeth, tintinweb, pi-crew, pi-mono, pi-superagents |
| **Thinking level per agent** | Set reasoning effort per agent type | edxeth, tintinweb, pi-crew, pi-superagents |
| **Tool allow/deny per agent** | Restrict which tools an agent can use | edxeth, tintinweb, pi-crew, pi-mono, pi-superagents |
| **Skill preloading** | Inject named skills into agent's system prompt | tintinweb, pi-superagents |
| **Agent override system** | Override agent config at runtime per-invocation without editing files | nicobailon, tintinweb, pi-superagents |
| **Ambient awareness** | Hidden context message showing available agents to the parent LLM | edxeth |
| **Agent ejection** | Export builtin agent as editable `.md` file for customization | tintinweb |
| **Model tier system** | Abstract model selection (cheap, balanced, max) configurable per-tier | pi-superagents, pi-superpowers-adapter |
| **Enforcement / methodology system** | Runtime injection of workflow rules (TDD, debug, review order) | pi-superpowers-plus, PanCodeInventory |

#### C. Execution & Lifecycle

How subagents are managed during execution:

| Pattern | Description | Who Uses It |
|---|---|---|
| **Async / fire-and-forget** | Parent does not wait; notified on completion | edxeth, nicobailon, tintinweb, pi-coordination, pi-crew, pi-mono, pi-peer, pi-superpowers-plus, pi-superagents, PanCodeInventory |
| **Sync / blocking** | Parent waits for child to complete before continuing | edxeth, nicobailon, tintinweb, pi-crew, pi-mono, pi-superpowers-plus, pi-superagents, PanCodeInventory |
| **Concurrency limits** | Maximum simultaneous background agents (queuing) | tintinweb, pi-crew, pi-mono, pi-coordination, pi-superpowers-plus |
| **Turn limits** | Maximum agentic turns per subagent | tintinweb, pi-crew, pi-interactive-shell |
| **Graceful turn shutdown** | "Wrap up" warning before hard abort at turn limit | tintinweb, pi-crew |
| **Mid-run steering** | Inject messages into a running agent to redirect | tintinweb |
| **Session resume** | Resume a completed agent preserving conversation context | tintinweb, pi-crew |
| **Subagent cancellation** | Kill or abort a running subagent | edxeth, tintinweb, pi-coordination, pi-crew, pi-peer, pi-superpowers-plus |
| **Subagent timeout** | Timeout mechanism for long-running agents | pi-crew, pi-interactive-shell, pi-superpowers-plus |
| **Progress streaming** | Stream tool calls and output back to parent in real-time | edxeth, tintinweb, pi-crew, pi-mono, pi-superpowers-plus, PanCodeInventory |
| **Subagent abort on parent exit** | Automatically terminate children when parent closes | edxeth |
| **Deadletter queue** | Tasks that exhaust retries go to a deadletter state | pi-crew, pi-peer |

#### D. Context Management

How context is handled between parent and child:

| Pattern | Description | Who Uses It |
|---|---|---|
| **Isolated context** | Child starts with a clean, empty context | All implementors |
| **Forked context** | Child inherits the parent's conversation history | edxeth, nicobailon, tintinweb, pi-agent-flow |
| **Context summarization** | Autonomous execution results collapsed into compact summary | pi-boomerang |
| **Context compaction monitoring** | Track context utilization and compactions | tintinweb |
| **Token-aware rendering** | Display context window utilization percentages | tintinweb, pi-mono, PanCodeInventory |
| **Context snapshot/restore** | Save and restore agent context across sessions | pi-agent-flow |

#### E. Orchestration & Workflow

Higher-level multi-agent patterns:

| Pattern | Description | Who Uses It |
|---|---|---|
| **Task dependency graph** | Tasks with explicit dependencies; independent tasks run in parallel | pi-coordination |
| **Workflow / pipeline** | Pre-defined multi-step agent sequences | nicobailon, pi-crew, pi-coordination, pi-mono, pi-superagents |
| **Review cycles** | Iterative review-fix loops | nicobailon, pi-coordination, pi-crew |
| **Supervisor / watcher** | Monitor agents for inactivity; nudge or restart | pi-coordination, pi-peer, pi-interactive-shell |
| **Discovered tasks** | Workers can add new tasks mid-run for planner review | pi-coordination |
| **Subtask decomposition** | Complex tasks broken into subtasks by the agent | pi-coordination, pi-crew |
| **Goal board** | Shared task board where peers claim/discover work | pi-peer |
| **Hive / swarm coordination** | Closed-loop supervisor dispatch for self-organizing agents | pi-peer |
| **Plan tool** | Scout + interview + elaborate → structured spec | pi-coordination |
| **Saved workflows** | Reusable multi-step workflow templates | nicobailon |
| **Workflow enforcement** | Runtime TDD/discipline enforcement during execution | pi-superpowers-plus, PanCodeInventory |

#### F. UI & Rendering

How subagents are visualized:

| Pattern | Description | Who Uses It |
|---|---|---|
| **Live TUI widget** | Persistent widget showing active agents, progress, status | edxeth, tintinweb, pi-crew, pi-coordination |
| **Subagent status overlay/list** | Interactive overlay showing active and recent subagent runs | tintinweb, pi-coordination, pi-crew, pi-superagents |
| **Conversation viewer** | Full conversation overlay for individual agents | tintinweb |
| **Settings overlay** | Interactive settings for subagent config (model, tiers, toggles) | tintinweb, pi-superagents |
| **Expanded/collapsed results** | Toggle between summary and detailed output | edxeth, tintinweb, pi-mono, PanCodeInventory |
| **Progress indicators** | Spinners, status icons, progress bars | tintinweb, pi-crew |
| **Token/cost display** | Show token usage and cost per agent | tintinweb, pi-mono, PanCodeInventory |
| **Tool call rendering** | Show individual tool calls made by agents | edxeth, tintinweb, pi-mono, PanCodeInventory |
| **Status dashboard** | Full-screen dashboard for multi-agent monitoring | pi-coordination, pi-crew |
| **Plan tracker TUI widget** | Task list with progress displayed in TUI | coctostan-pi-superpowers, pi-superpowers-plus |
| **Completion notifications** | Styled notifications when background agents complete | nicobailon, tintinweb, pi-crew, pi-interactive-shell, PanCodeInventory |
| **Agent output streaming** | Real-time output streaming in the parent chat | edxeth, tintinweb, pi-agent-flow, pi-mono, PanCodeInventory |
| **Agent picker / interactive menu** | Select agents from a list in the UI | tintinweb, pi-crew |

#### G. Scheduling

How agents can be scheduled to run later:

| Pattern | Description | Who Uses It |
|---|---|---|
| **Cron scheduling** | Scheduled recurring runs via cron expressions | tintinweb |
| **Interval scheduling** | Repeating interval (`5m`, `1h`) | tintinweb |
| **One-shot delay** | Run once at a future time | tintinweb |
| **Session-scoped schedules** | Schedule lifecycle tied to session; resets on `/new` | tintinweb |

#### H. Integration & Extensibility

How extensions integrate with each other:

| Pattern | Description | Who Uses It |
|---|---|---|
| **Event bus** | Lifecycle events emitted for other extensions to react | tintinweb |
| **Cross-extension RPC** | Other extensions can spawn/stop subagents programmatically | tintinweb |
| **Agent-to-agent messaging** | Direct communication between agents (A2A) | pi-coordination, pi-intercom, pi-peer |
| **File reservation** | Prevent concurrent edits to the same file | pi-coordination |
| **Inter-process messaging** | 1:1 messaging between Pi sessions via local broker | pi-intercom (integrates with nicobailon) |

#### I. Storage & Persistence

How state is maintained:

| Pattern | Description | Who Uses It |
|---|---|---|
| **Durable run state** | Task/run state persisted to disk, survives crashes | pi-coordination, pi-crew, pi-peer, pi-superagents |
| **Persistent agent memory** | Project/local/user scoped memory for subagents | tintinweb |
| **Run history** | Persisted JSONL/ledger of subagent runs | pi-coordination, pi-crew, pi-peer, pi-superagents |
| **Run bundle export/import** | Export and import complete run bundles | pi-crew |
| **Control ledger** | Durable JSONL log of subagent lifecycle events | pi-peer |
| **Persistent settings** | Runtime configuration persisted across restarts | tintinweb, pi-coordination |

#### J. Advanced Isolation

How agents are isolated from each other:

| Pattern | Description | Who Uses It |
|---|---|---|
| **Git worktree isolation** | Each agent works in an isolated git worktree | tintinweb, pi-crew, pi-peer, pi-superagents |
| **Interactive shell overlays** | Run CLI tools in an observable TUI overlay | pi-interactive-shell |
| **Terminal multiplexer (tmux/zellij)** | Integrate with terminal multiplexers for panes | edxeth |
| **Child-safe boundary enforcement** | Children don't inherit parent's ability to spawn subagents | nicobailon |

#### K. Observability & Telemetry

| Pattern | Description | Who Uses It |
|---|---|---|
| **Cost tracking** | Track and report cost per subagent run | edxeth, tintinweb, pi-crew, pi-mono, pi-coordination, PanCodeInventory |
| **Token usage tracking** | Track input/output/cache token counts | tintinweb, pi-crew, pi-mono |
| **Prometheus / OTLP metrics** | Export metrics to Prometheus or OpenTelemetry | pi-crew |
| **Subagent tracing spans** | Distributed tracing of subagent lifecycle | rpiv-telemetry (via tintinweb events) |
| **Heartbeat monitoring** | Detect stale/failed subagents | pi-crew, pi-peer |

---

### Feature Matrix

| # | Feature | edxeth | nicobailon | tintinweb | pi-coord | pi-crew | pi- flow | pi-mono | pi-peer | pi- ishell | pi- boomerang | spp | psa | pci |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | **Spawn Models** | | | | | | | | | | | | | |
| 1 | Single spawn | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 2 | Parallel spawn | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ✅ |
| 3 | Chain spawn | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ |
| 4 | Background spawn | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 5 | Foreground/interactive spawn | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| 6 | Dispatch spawn | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| 7 | Peer-to-peer spawn | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 8 | Orchestrator mode | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| | **Agent Definitions** | | | | | | | | | | | | | |
| 9 | Markdown agent files | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| 10 | Agent discovery (dir scan) | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ |
| 11 | Builtin agent types | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| 12 | Custom agent types | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| 13 | Model selection per agent | ✅ | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 14 | Thinking level per agent | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 15 | Tool allow/deny per agent | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 16 | Skill preloading | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 17 | Agent override system | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 18 | Ambient awareness | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 19 | Agent ejection | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 20 | Model tier system | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 21 | Enforcement / methodology system | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| | **Execution & Lifecycle** | | | | | | | | | | | | | |
| 22 | Async / fire-and-forget | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 23 | Sync / blocking | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 24 | Concurrency limits | ❌ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| 25 | Turn limits | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| 26 | Graceful turn shutdown | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 27 | Mid-run steering | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 28 | Session resume | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 29 | Subagent cancellation | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ |
| 30 | Subagent timeout | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ |
| 31 | Progress streaming | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| 32 | Auto-kill on parent exit | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 33 | Deadletter queue | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| | **Context Management** | | | | | | | | | | | | | |
| 34 | Isolated (fresh) context | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 35 | Forked context inheritance | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 36 | Context summarization | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ |
| 37 | Context snapshot/restore | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| | **Orchestration & Workflow** | | | | | | | | | | | | | |
| 38 | Task dependency graph | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 39 | Workflow / pipeline | ❌ | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 40 | Review cycles / fix loops | ❌ | ✅ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 41 | Supervisor / watcher | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| 42 | Discovered tasks | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 43 | Subtask decomposition | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 44 | Goal board | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 45 | Hive / swarm coordination | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 46 | Plan tool | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 47 | Saved workflows | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| | **UI & Rendering** | | | | | | | | | | | | | |
| 48 | Live TUI widget | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 49 | Conversation viewer | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 50 | Expanded/collapsed results | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| 51 | Progress indicators | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 52 | Token/cost display | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| 53 | Tool call rendering | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| 54 | Status dashboard | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 55 | Completion notifications | ❌ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ |
| 56 | Agent output streaming | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| | **Scheduling** | | | | | | | | | | | | | |
| 57 | Cron scheduling | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 58 | Interval scheduling | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 59 | One-shot delay scheduling | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 60 | Session-scoped schedules | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| | **Integration & Extensibility** | | | | | | | | | | | | | |
| 61 | Event bus / lifecycle events | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 62 | Cross-extension RPC | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 63 | Agent-to-agent messaging | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 64 | File reservation | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| | **Storage & Persistence** | | | | | | | | | | | | | |
| 65 | Durable run state | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 66 | Persistent agent memory | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 67 | Run bundle export/import | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 68 | Control ledger (JSONL) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 69 | Persistent settings | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| | **Advanced Isolation** | | | | | | | | | | | | | |
| 70 | Git worktree isolation | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 71 | Interactive shell overlays | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| 72 | Terminal multiplexer (tmux/zellij) | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 73 | Child-safe boundary enforcement | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| | **Specialized Subagent UIs** | | | | | | | | | | | | | |
| 74 | Live TUI widget (persistent above-editor) | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 75 | Subagent status overlay/list | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 76 | Conversation viewer (full transcript) | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 77 | Settings overlay (subagent config) | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 78 | Status dashboard (full-screen) | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 79 | Plan tracker TUI progress widget | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| 80 | Agent picker / interactive agent menu | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| | **Memory & Run History** | | | | | | | | | | | | | |
| 81 | Persistent agent memory (scopes) | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 82 | Run history (persisted JSONL/ledger) | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 83 | Durable task/run state | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 84 | Run bundle export/import | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| | **Observability & Telemetry** | | | | | | | | | | | | | |
| 85 | Cost tracking | ✅ | ❌ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| 86 | Token usage tracking | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 87 | Prometheus / OTLP metrics | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 88 | Heartbeat monitoring | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 89 | Subagent tracing/spans | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| | **Workflow Enforcement** | | | | | | | | | | | | | |
| 90 | TDD discipline enforcement | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |
| 91 | Verification gating (commit/push) | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ |
| 92 | Workflow phase tracking | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ |

---

### Feature Prevalence Analysis

#### Most Common Features (10+ implementors out of 13)

These are the **universal** building blocks of any subagent extension:

| Feature | Count | Extensions |
|---|---|---|
| Single spawn | **13/13** | All implementors |
| Background spawn | **13/13** | All implementors |
| Isolated (fresh) context | **13/13** | All implementors |
| Async / fire-and-forget | **13/13** | All implementors |
| Sync / blocking | **11/13** | All except pi-agent-flow, pi-boomerang |
| Parallel spawn | **11/13** | All except pi-interactive-shell, pi-boomerang |
| Agent discovery (dir scan) | **8/13** | edxeth, tintinweb, pi-coordination, pi-crew, pi-mono, pi-superpowers-plus, pi-superagents, PanCodeInventory |
| Progress streaming | **8/13** | edxeth, tintinweb, pi-coordination, pi-crew, pi-agent-flow, pi-mono, pi-superpowers-plus, PanCodeInventory |
| Custom agent types | **7/13** | edxeth, nicobailon, tintinweb, pi-crew, pi-mono, pi-superagents, PanCodeInventory |
| Agent output streaming | **7/13** | edxeth, tintinweb, pi-coordination, pi-crew, pi-agent-flow, pi-mono, PanCodeInventory |
| Builtin agent types | **8/13** | nicobailon, tintinweb, pi-coordination, pi-crew, pi-agent-flow, pi-mono, pi-superagents, PanCodeInventory |
| Cost tracking | **6/13** | edxeth, tintinweb, pi-coordination, pi-crew, pi-mono, PanCodeInventory |

#### Moderately Common Features (4-6 implementors)

| Feature | Count | Extensions |
|---|---|---|
| Chain spawn | **7/13** | edxeth, nicobailon, tintinweb, pi-mono, pi-peer, pi-superpowers-plus, pi-superagents |
| Markdown agent files | **6/13** | edxeth, tintinweb, pi-coordination, pi-crew, pi-mono, pi-superagents, PanCodeInventory |
| Model selection per agent | **5/13** | edxeth, tintinweb, pi-crew, pi-mono, pi-superagents |
| Concurrency limits | **5/13** | tintinweb, pi-coordination, pi-crew, pi-mono, pi-superpowers-plus |
| Workflow / pipeline | **4/13** | nicobailon, pi-coordination, pi-crew, pi-mono, pi-superagents |
| Subagent cancellation | **6/13** | edxeth, tintinweb, pi-coordination, pi-crew, pi-peer, pi-superpowers-plus |
| Token/cost display | **4/13** | tintinweb, pi-crew, pi-mono, PanCodeInventory |
| Completion notifications | **5/13** | nicobailon, tintinweb, pi-crew, pi-interactive-shell, PanCodeInventory |
| Foreground/interactive spawn | **4/13** | edxeth, nicobailon, tintinweb, pi-crew, pi-interactive-shell |
| Forked context inheritance | **4/13** | edxeth, nicobailon, tintinweb, pi-agent-flow |
| Live TUI widget | **4/13** | edxeth, tintinweb, pi-coordination, pi-crew |
| Subagent timeout | **3/13** | pi-crew, pi-interactive-shell, pi-superpowers-plus |
| Token usage tracking | **3/13** | tintinweb, pi-crew, pi-mono |
| Supervisor / watcher | **4/13** | pi-coordination, pi-crew, pi-peer, pi-interactive-shell |
| Git worktree isolation | **4/13** | tintinweb, pi-crew, pi-peer, pi-superagents |
| Durable run state | **4/13** | pi-coordination, pi-crew, pi-peer, pi-superagents |
| Tool allow/deny per agent | **5/13** | edxeth, tintinweb, pi-crew, pi-mono, pi-superagents |
| Thinking level per agent | **4/13** | edxeth, tintinweb, pi-crew, pi-superagents |

#### Rare Features (1-2 implementors)

These are **differentiators** — unique capabilities that only a few extensions offer:

| Feature | Count | Extensions |
|---|---|---|
| Orchestrator mode | **1** | edxeth |
| Ambient awareness | **1** | edxeth |
| Terminal multiplexer (tmux/zellij) | **1** | edxeth |
| Auto-kill on parent exit | **1** | edxeth |
| Saved workflows | **1** | nicobailon |
| Child-safe boundary enforcement | **1** | nicobailon |
| Agent ejection | **1** | tintinweb |
| Mid-run steering | **1** | tintinweb |
| Event bus / lifecycle events | **1** | tintinweb |
| Cross-extension RPC | **1** | tintinweb |
| Persistent agent memory (scopes) | **1** | tintinweb |
| Conversation viewer | **1** | tintinweb |
| Settings overlay (subagent config) | **1** | tintinweb, pi-superagents (shared) |
| Cron / Interval / One-shot scheduling | **1** | tintinweb |
| Context summarization | **1** | pi-boomerang |
| Task dependency graph | **1** | pi-coordination |
| Plan tool (scout+interview+spec) | **1** | pi-coordination |
| Discovered tasks | **1** | pi-coordination |
| File reservation | **1** | pi-coordination |
| Prometheus / OTLP metrics | **1** | pi-crew |
| Run bundle export/import | **1** | pi-crew |
| Context snapshot/restore | **1** | pi-agent-flow |
| Peer-to-peer spawn | **1** | pi-peer |
| Goal board | **1** | pi-peer |
| Hive / swarm coordination | **1** | pi-peer |
| Control ledger (JSONL) | **1** | pi-peer |
| Dispatch spawn | **1** | pi-interactive-shell |
| Interactive shell overlays | **1** | pi-interactive-shell |
| Graceful turn shutdown | **2** | tintinweb, pi-crew |
| A2A messaging | **2** | pi-coordination, pi-peer |
| Deadletter queue | **2** | pi-crew, pi-peer |
| Heartbeat monitoring | **2** | pi-crew, pi-peer |
| Skill preloading | **2** | tintinweb, pi-superagents |
| Agent override system | **3** | nicobailon, tintinweb, pi-superagents |
| Session resume | **2** | tintinweb, pi-crew |
| Turn limits | **3** | tintinweb, pi-crew, pi-interactive-shell |
| Plan tracker TUI widget | **2** | coctostan-pi-superpowers, pi-superpowers-plus |
| Workflow enforcement | **2** | pi-superpowers-plus, PanCodeInventory |
| TDD discipline enforcement | **2** | pi-superpowers-plus, PanCodeInventory |
| Model tier system | **2** | pi-superagents, pi-superpowers-adapter |
| Plannotator integration | **1** | pi-superagents |
| Subagent status overlay | **3** | tintinweb, pi-coordination, pi-crew, pi-superagents |
| Run history persistence | **2** | pi-superagents, pi-peer |

---

### Key Architectural Takeaways

1. **The universal core** — Every subagent extension provides single spawn, background execution, isolated context, and async fire-and-forget. These are the minimum viable subagent pattern.

2. **Parallel spawn is nearly universal** (11/13) — Only pi-interactive-shell and pi-boomerang lack it.

3. **Chain spawn is split** (7/13) — Present in general-purpose subagent frameworks but absent from orchestration-focused systems that prefer task graphs or pipelines.

4. **Three distinct architectural approaches**:
   - **General-purpose subagent frameworks** (edxeth, nicobailon, tintinweb, pi-mono, pi-superpowers-plus, pi-superagents, PanCodeInventory) — Focus on flexible delegation with multiple spawn modes, agent files, and rich UI
   - **Orchestration systems** (pi-coordination, pi-crew) — Focus on task graphs, durable state, supervisors, and multi-agent workflows
   - **Specialized spawners** (pi-agent-flow, pi-peer, pi-interactive-shell, pi-boomerang) — Focus on a specific pattern (flows, peer-to-peer, CLI overlays, autonomous summarization)

5. **Superpowers-based extensions form a new cluster** (pi-superpowers-plus, pi-superagents, PanCodeInventory) — All provide workflow-guided agents with enforcement/methodology systems, targeting the Scout→Think→Plan→Implement→Review→Debug pipeline. They share the Superpowers DNA but differ in execution: pi-superpowers-plus adds a lightweight subagent + workflow monitor, pi-superagents adds Plannotator integration + model tiers + rich overlay UIs, and PanCodeInventory adds a toggleable `/super` enforcement mode with 8 specialized tools.

6. **tintinweb-pi-subagents remains the most feature-rich** — It uniquely implements scheduling, steering, event bus, RPC, conversation viewer, persistent agent memory, settings overlay, and agent ejection.

7. **pi-coordination is unique in task modeling** — It's the only extension with dependency graphs, discovered tasks, a dedicated plan tool, and file reservations.

8. **pi-peer is unique in multi-machine patterns** — Goal board, hive/swarm, peer discovery, and control ledgers are exclusive to peer-to-peer coordination.

9. **pi-superpowers-plus and PanCodeInventory share a unique enforcement angle** — They're the only extensions with TDD discipline enforcement, verification gating on git commands, and workflow phase tracking, making them "opinionated" runtime extensions rather than pure delegation tools.
