# Architecture: pi-crew

## Overview

**Package:** `pi-crew` v0.5.5 | **Author:** baphuongna | **Type:** Standalone multi-agent team orchestration

Coordinate AI agent teams inside Pi with durable state, parallel execution, worktree isolation, async/background runs, observability, and safe defaults. The most comprehensive and production-ready team orchestration extension in the ecosystem.

## Architecture Pattern

### Four-Layer Architecture

```
┌─────────────────────────────────────────────────────┐
│  Extension Layer (src/extension/)                    │
│  registration, tools, commands, notifications,       │
│  observability, scheduler, RPC, autonomous policy    │
├─────────────────────────────────────────────────────┤
│  Runtime Layer (src/runtime/)                        │
│  team-runner, task-runner, child-pi, task-graph,     │
│  pipeline-runner, chain-runner, worktree, heartbeat  │
├─────────────────────────────────────────────────────┤
│  State Layer (src/state/)                            │
│  state-store, artifact-store, event-log, locks,      │
│  mailbox, run-cache, blob-store, decision-ledger     │
├─────────────────────────────────────────────────────┤
│  UI/Observability Layer (src/ui/)                    │
│  crew-widget, run-dashboard, transcript-viewer,      │
│  tool-render, heartbeat-aggregator, overlays         │
└─────────────────────────────────────────────────────┘
```

### Key Integration Points with Pi

| Surface | Details |
|---------|---------|
| **Tools** | `team` (28+ actions), `Agent`/`crew_agent`, `get_subagent_result`, `steer_subagent` (with Claude-style aliases) |
| **Commands** | `/teams`, `/team-*` (20+ commands), `/skill-list`, `/skill-create` |
| **Lifecycle hooks** | `session_start`, `session_before_switch`, `session_shutdown`, `tool_call`, `resources_discover` |
| **Cross-extension RPC** | `Symbol.for("pi-crew:registry")` for inter-extension communication |

## Core Subsystem Architecture

### 1. Team Runner (`team-runner.ts`)

Drives workflow execution:
1. Reads task graph from plan
2. Resolves ready set (tasks whose dependencies are satisfied)
3. Applies concurrency limits
4. Executes batch
5. Merges results monotonically (no regressing completed tasks)

### 2. Task Runner (`task-runner.ts`)

Per-task execution:
1. Prepares workspace
2. Renders prompt with task context
3. Resolves model from config
4. Launches worker (`child-pi.ts`)
5. Applies budget tracking, verification gates, retry logic

### 3. Child Pi (`child-pi.ts` + `child-pi-pool.ts`)

Default worker runtime:
- Spawns real `pi` child processes with JSONL I/O
- Windows-safe `spawn()` with post-exit stdio guards
- Pool management for reusable workers

### 4. State Management

Run state persisted on disk at `<crewRoot>/state/runs/{runId}/`:
- `manifest.json` — metadata, status, artifacts, async PID
- `tasks.json` — task graph with per-task status
- `events.jsonl` — append-only event log
- `agents/{taskId}/*` — per-agent state

Artifacts at `<crewRoot>/artifacts/{runId}/`: goal, prompts, results, logs, transcripts, metadata.

### 5. Resource Discovery (3-Layer Merge)

Builtin (package) → User (`~/.pi/agent/`) → Project (`.crew/` or `.pi/teams/`)

Project can add new names but **cannot shadow** builtin/user.

### 6. Runtime Modes

| Mode | Description |
|------|-------------|
| `auto` (default) | Child-process unless overridden |
| `child-process` | Spawn real `pi` child processes |
| `scaffold` | Dry-run with prompt rendering |
| `live-session` | Experimental in-process execution |

## Key Design Patterns

1. **Durable-first state** — Every run is on disk. All readers read the same state files.
2. **Monotonic task state** — Parallel snapshots cannot regress completed/failed tasks.
3. **Lazy loading** — Heavy modules imported async with caching for fast startup.
4. **Depth guard** — `parent-guard.ts` prevents runaway subagent nesting (max depth: 2).
5. **Heartbeat monitoring** — Polls manifest state for stale workers.
6. **Overflow recovery** — State machine for handling broken runs.