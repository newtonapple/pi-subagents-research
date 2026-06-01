# Architecture: pi-coordination

## Overview

**Type:** Standalone multi-agent coordination (no npm package) | **Author:** badlogic (nicobailon) | **Entry:** `index.ts`

Multi-agent coordination with parallel task execution, dependency graphs, and review cycles. Implements a two-track architecture: `plan` tool for design and `coordinate` tool for execution. Contains a full subagent runner, supervisor loop, A2A messaging, and comprehensive observability.

## Architecture Pattern

### Two-Track Architecture

```
┌──────────────────────────────────────────────┐
│              PLAN TOOL                        │
│  Input: Prose/idea → TASK-XX spec             │
│  Interview → Scout → Elaborate → Structure    │
└──────────────────┬───────────────────────────┘
                   │ spec.md
                   ▼
┌──────────────────────────────────────────────┐
│           COORDINATE TOOL                     │
│  Input: TASK-XX spec → Completed work        │
│  Validate → Dispatch → Workers → Review → Fix│
└──────────────────────────────────────────────┘
```

### Core Philosophy (Ralph Wiggum Pattern)

- **Stateless agents** — fresh context each time
- **Stateful files** — tasks.json, state.json survive crashes
- **One task per agent** — focused execution

### Agent Roles (5 agents)

| Agent | Model | Purpose |
|-------|-------|---------|
| coordinator | claude-opus-4-5 | Manages workflow, spawns workers, creates contracts |
| worker | claude-opus-4-5 | Executes tasks, writes code |
| scout | claude-haiku-4-5 | Codebase analysis, structured context |
| planner | default | Converts requirements to TASK-XX format |
| reviewer | claude-opus-4-5 | Code review with JSON output |

### Key Modules

**Plan Tool (`plan/`):** Interview → Scout → Elaborate (100K tokens, no tools) → Structure → Handoff

**Coordinate Engine (`coordinate/`):**
- `pipeline.ts` — Phase orchestration state machine
- `state.ts` — File-based storage for tasks, workers, events
- `task-queue.ts` — Priority-aware, dependency-aware dispatch
- `supervisor.ts` — Monitors workers for inactivity, nudges, restarts
- `coordinator-tools/` — 9 tools for coordinator agent
- `worker-tools/` — 4 unified tools (agent_chat, agent_sync, agent_work, file_reservations)

**Observability (`coordinate/observability/`):** Events, spans, decisions, causality, errors, resources, snapshots — all captured to disk.

**Validation (`coordinate/validation/`):** Post-hoc and streaming invariant checking for session lifecycle, worker lifecycle, contracts, costs, reservations, causality, phases, resources.

### Data Flow

```
plan({ input }) → Interview → Scout → Elaborate → TASK-XX spec
coordinate({ plan }) → Validate → Coordinator → Workers → Integration → Review → Fixes → Complete
```

State persisted to `coordDir/`: tasks.json, state.json, cost.json, events.jsonl, per-worker context files.