# Architecture: tintinweb-pi-subagents

**Package:** `@tintinweb/pi-subagents` v0.8.0 | **Author:** tintinweb

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tool registration** | 3 tools via `pi.registerTool(defineTool(...))`: `Agent` (spawn), `get_subagent_result` (poll), `steer_subagent` (mid-run inject) |
| **Commands** | `/agents` — interactive menu for running agents, types, scheduled jobs, create wizard, settings |
| **Lifecycle hooks** | `session_start`, `session_before_switch`, `session_shutdown`, `tool_execution_start` via `pi.on()` |
| **Custom message renderer** | `pi.registerMessageRenderer<NotificationDetails>("subagent-notification")` for themed background-completion notifications |
| **Event bus (emit)** | 10+ typed events on `pi.events`: `subagents:ready`, `subagents:created`, `subagents:started`, `subagents:completed`, `subagents:failed`, `subagents:steered`, `subagents:compacted`, `subagents:scheduled` (various), `subagents:scheduler_ready`, `subagents:settings_loaded`, `subagents:settings_changed` |
| **Event bus (listen)** | 3 RPC handlers (`subagents:rpc:{ping,spawn,stop}`) with `requestId`-scoped reply channels |
| **Global singleton** | `Symbol.for("pi-subagents:manager")` — exposes manager via Node.js symbol pattern for cross-package consumers |
| **Session history** | `pi.appendEntry("subagents:record")` persists final records |

## Logging

- **Console warnings** — `console.warn("[pi-subagents] ...")` for non-critical failures (e.g. scheduler startup failure)
- **Settings failures** — Downgraded to toast warning via `ctx.ui.toast()` instead of crashing
- **No structured logging module** — No file-based JSONL logger; relies on Pi's session history and console

## UI / Rendering

| Component | Location | Details |
|-----------|----------|---------|
| **Agent Widget** | `src/ui/agent-widget.ts` (533 LOC) | Persistent above-editor widget: animated braille spinner (10 frames at 80ms), per-agent stats (turns, tools, lifetime tokens, context % color-coded, compaction count, elapsed), auto-collapse when >12 lines, linger policy (completed=1 turn, error=2 turns) |
| **Conversation Viewer** | `src/ui/conversation-viewer.ts` (261 LOC) | Modal overlay with live scrollable session messages; auto-scroll, pause-on-scroll-up; PgUp/PgDn/Shift+arrows; capped at 70% terminal height, 90% width |
| **Schedule Menu** | `src/ui/schedule-menu.ts` (104 LOC) | Minimal: list scheduled jobs, select to cancel with confirm |
| **Tool call rendering** | Inline in tool call/result renderers | Custom expanded/collapsed display with agent-type colors |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **In-process via Pi SDK** — Uses `pi.createAgentSession()` to create child sessions within the same process
- **No `child_process.spawn()`** — Children run as in-process Pi sessions, not separate OS processes
- **No `child_process.fork()`** — No IPC channel, no detached process

### Communication
- **Session subscription callbacks** — Events streamed via `session.subscribe()`: `turn_end`, `message_end`, `text_delta`, `tool_exec`, `compaction_end`
- **Result consumed** — Return value `{ responseText, session, aborted, steered }`

### Lifecycle
- `AgentManager` (`agent-manager.ts`) — Tracks all running agents in memory map
- Foreground agents bypass queue; background agents queued if `runningBackground >= maxConcurrent` (default 4)
- Scheduled fires use `bypassQueue: true`
- Queue drains as agents complete
- Graceful max_turns: soft steer → grace turns (default 5) → hard `session.abort()` → status "aborted"
- Lifetime token accumulator survives compaction

### Artifacts
- **Output files** — JSONL transcript written via `streamToOutputFile()` at configurable path
- **Memory files** — `MEMORY.md` index (max 200 lines) in per-scope directories
- **Schedule store** — `<cwd>/.pi/subagent-schedules/<sessionId>.json` (PID-locked)
- **Settings files** — `<cwd>/.pi/subagents.json` (project) and `~/.pi/agent/subagents.json` (global)
- **No temp/packet files** — Session artifacts live inside Pi's built-in session management

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Project settings | `<cwd>/.pi/subagents.json` | 6 fields: maxConcurrent, defaultMaxTurns, graceTurns, defaultJoinMode, schedulingEnabled, scopeModels |
| Global settings | `~/.pi/agent/subagents.json` | Same schema, project overrides global |
| Agent frontmatter | `.pi/agents/<name>.md` | 17 frontmatter fields per agent type |
| CLI/env | `PI_SUBAGENT_*` env vars | Not used; all config via files |
| Sanitization | Settings clamps: maxConcurrent ≤ 1024, maxTurns ≤ 10k, graceTurns ≤ 1k |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Settings | `subagents.json` (global + project) | ✅ Yes |
| Agent records | `pi.appendEntry("subagents:record")` | ✅ Yes (in session history) |
| Memory | `~/.pi/agent-memory/`, `<cwd>/.pi/agent-memory/`, `.pi/agent-memory-local/` | ✅ Yes |
| Schedules | `<cwd>/.pi/subagent-schedules/<sessionId>.json` (PID-locked) | ✅ Yes |
| Output transcripts | Configurable JSONL path | ✅ Yes |
| Running agent state | In-memory `AgentManager` map | ❌ No (lost on restart) |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Scheduler startup failure | `console.warn()` toast — non-fatal, other features continue |
| Settings persist failure | Downgraded to toast warning |
| Agent execution error | Status set to `error`, event emitted (`subagents:failed`) |
| Max turns reached | Soft steer → grace → hard abort; status: `aborted` (red ✗) |
| Worktree failure | Status set to `error` |
| Symlink attacks | Rejected at every layer (intentional deviation from Pi) |
| Path traversal | Rejected in custom agent loading and skill discovery |
| Lifetime token overflow | Guarded via accumulator, not allowed to over-count |
| Missing model | First tries exact match, then fuzzy match; if all fail, error returned