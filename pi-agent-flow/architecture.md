# Architecture: pi-agent-flow

**Package:** `pi-agent-flow` v2.2.27 | **Author:** tuanhung303

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tools** | `flow` (multi-agent dispatcher), `trace` (quick reads), `batch` (file+bash+web), `batch_read` (read-only), `batch_bash_poll` (async bash), `ask_user` (interactive prompt), `timed_bash` (bash with timing) |
| **Commands** | `/flow`, `/loop`, `/settings`, `/warp` (session migration) |
| **Lifecycle hooks** | `session_start`, `session_shutdown`, `turn_start`, `before_agent_start`, `context`, `session_before_compact`, `session_compact` (8 hooks total) |
| **Plugin API** | Events emitted: `pi-agent-flow:ready` (exposes `PiAgentFlowAPI`), `pi-agent-flow:complete` (per-flow metrics), `pi-agent-flow:shutdown` (exit reason) |
| **CLI flags** | `--flow-max-depth`, `--flow-model-config`, `--flow-mode`, `--flow-lite-model`, `--flow-max-concurrency`, `--flow-complexity`, `--tool-optimize`, `--no-steering`, `--no-animation` |

## Logging

- **Debug logging** — Configurable via `--flow-debug` CLI flag
- **Settings resolver** — `src/config/log.ts` for logging utilities
- **Goal state** — In-memory store, no persistence to disk
- **No file-based event logger** — Events emitted via in-process plugin API

## UI / Rendering

| Component | Details |
|-----------|---------|
| **Flow result rendering** | `src/tui/render.ts` — structured flow call/result display |
| **Body rendering** | `src/tui/body-render.ts` — body content display |
| **Context token display** | `src/tui/context-display.ts` — live token estimates with streaming |
| **Scramble/glitch animation** | `src/tui/scramble/` — full animation engine (manager, algorithm, timer, lifecycle, constants) |
| **Live session state** | `src/tui/flow-live-state.ts` — begin/end state management |
| **Group rendering** | `src/tui/grouping.ts` — result grouping logic |
| **Header rendering** | `src/tui/header.ts` — flow header with colors |
| **ANSII color scheme** | `src/tui/flow-colors.ts` — color configuration |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **`child_process.spawn()`** — Each flow spawns an isolated `pi` child process via `runner.ts`
- **No in-process execution** — All flows are separate OS processes
- **Tool optimization by depth** — Depth 0 (root): read-only tools + flow dispatch; Depth > 0: full tools + flow nesting

### Communication
- **JSON-mode streaming** — Child processes run with `--mode json`, streaming JSON-lines events
- **Stdout parsing** — `runner.ts` parses tokens, TPS, context estimates from stream
- **CLI args** — `buildFlowArgs()` constructs CLI args including mode, session, activation directive
- **Activation directive** — Child receives `<mission>` with intent, acceptance criteria, concerns as first message

### Lifecycle
- `executor.ts` — Top-level orchestrator: detects cycles, groups build+audit, resolves models, dispatches
- `execute-single.ts` — Single flow execution with model failover (primary → fallback)
- `runner.ts` — Spawns child, manages timeouts (multi-stage), handles abort signals
- `cycle-guard.ts` — Cycle detection against ancestorFlowStack, ghost results, failover heuristics
- `complexity.ts` — Maps complexity to timeout: snap(120s), simple(300s), moderate(600s), complex(900s), intricate(1200s)
- `continuation.ts` — Auto-continuation / wakeup hook for paused flows
- `process-lifecycle.ts` — Child process group management + signal handling
- `session-registry.ts` — CWD→session ID tracking for continuation

### Artifacts
- **Fork session snapshot** — JSONL with 6-stage compression (core-2 sanitization pipeline)
- **Structured output** — JSON block extracted from final assistant response
- **Goal state** — In-memory store via `store.ts`
- **No persistent files** — No file-based logs, no temp files (snapshots are in-memory)

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Settings file | `~/.pi/agent/settings.json` | `flowModelConfigs`, `flowTierModels`, `steeringEnabled`, `animationEnabled`, `bodyVerbosity`, `contextCompression` |
| CLI flags | 20+ `--flow-*` flags | Max depth, prevent cycles, model configs, concurrency, complexity, steering |
| Agent definitions | `agents/*.md`, `~/.pi/agent/agents/*.md`, `.pi/agents/*.md` | YAML frontmatter: tier, contextProfile, maxDepth, tools, model, thinking |
| Builtin tiers | lite, flash, full | Model tier system mapped to concrete models via settings |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Goal state | In-memory (`store.ts`) | ❌ No |
| Settings | `settings.json` | ✅ Yes |
| Agent definitions | `.md` files | ✅ Yes |
| Running flows | In-memory | ❌ No |
| Session registry | In-memory | ❌ No |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Timeout | Multi-stage: warning (2m before) → urge (135s before) → hard timeout → grace → SIGKILL |
| Model failure | Primary → fallback model failover per flow |
| Cycle detection | Prevents recursive spawning via ancestorFlowStack |
| Depth violation | Default max depth 3, configurable per flow |
| Project agent confirmation | UI prompt warns about repo-controlled agents |
| ping-pong audit failure | Rework loop cycles until pass or maxCycles |
| Snapshot compression loss | 6-stage pipeline is lossy for long sessions; acknowledged |