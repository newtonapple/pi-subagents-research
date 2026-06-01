# Architecture: pi-intercom

**Package:** `pi-intercom` v0.6.0 | **Author:** Nico Bailon

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tool** | `intercom` — actions: list, send, ask (blocking), reply, pending, status via `pi.registerTool()` |
| **Subagent tool** | `contact_supervisor` — conditional, only in child sessions when pi-subagents env vars present |
| **Lifecycle hooks** | `session_start` (connect broker), `session_shutdown` (disconnect), `turn_start/end` (reply tracking), `agent_start/end` (presence sync), `tool_execution_start/end` (tool status), `model_select` (model update) — 10 hooks total |
| **Custom event listeners** | `subagent:control-intercom`, `subagent:result-intercom` — relay subagent messages |
| **Custom event emit** | `subagent:result-intercom-delivery` — ack back to pi-subagents |
| **Message renderer** | `pi.registerMessageRenderer("agent_message")` — renders incoming messages as boxed cards |
| **Broker protocol** | Length-prefixed JSON over Unix sockets (macOS/Linux) or Windows named pipes |

## Logging

- **No dedicated logging module** — No file-based logger
- **Message delivery logs** — `delivered` / `delivery_failed` broker messages
- **Presence tracking** — Session info (name, cwd, model, PID, status) broadcast via broker
- **No JSONL or event log** — Messages live in Pi session history only

## UI / Rendering

| Component | Details |
|-----------|---------|
| **Session List Overlay** | `ui/session-list.ts` — Keyboard-navigable (↑↓, Enter, Escape), shows cwd/model/tags, max 8 visible with scrolling |
| **Compose Overlay** | `ui/compose.ts` — Single-line message input, Enter to send, Escape to cancel |
| **Inline Message Component** | `ui/inline-message.ts` — Boxed card with sender info, reply hint, attachment names, full terminal width |
| **Config Overlay** | `config-overlay.ts` — Settings management (in pi-messenger, not pi-intercom) |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **No subagent spawning** — This extension does NOT spawn child processes
- **Inter-process communication** — Provides messaging infrastructure that subagents use

### Communication (Broker Architecture)
- **Hub-and-spoke** — Broker process (Unix socket or Windows named pipe) routes messages between Pi sessions
- **Auto-spawned broker** — `broker/spawn.ts` with file lock preventing duplicates; PID-based staleness check; retries 5 times if lock is stale
- **Length-prefixed JSON** — 4-byte big-endian length + UTF-8 JSON payload per message
- **Client reconnect** — Exponential backoff: 1s → 2s → 5s → 10s → 30s
- **Idle-gated delivery** — Busy sessions queue messages; non-interactive sessions auto-reply "busy"

### Lifecycle (Broker)
- `broker/broker.ts` — Session registry (Map), message router (by name or session ID), presence broadcast, auto-shutdown after 5s idle
- `broker/client.ts` — IntercomClient: connection management, message send/list, presence updates, pending request tracking
- `reply-tracker.ts` — Manages inbound ask state: pending asks, auto-prune after 10min, turn context

### Artifacts
- `~/.pi/agent/intercom/broker.sock` — Unix domain socket
- `~/.pi/agent/intercom/broker.pid` — Broker process ID
- `~/.pi/agent/intercom/broker.spawn.lock` — Spawn lock (PID + timestamp)
- `~/.pi/agent/intercom/config.json` — User configuration
- **No subagent artifacts** — No temp files, no session files

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Global config | `~/.pi/agent/intercom/config.json` | enabled, brokerCommand, brokerArgs, confirmSend, replyHint, status |
| Env vars | `PI_SUBAGENT_ORCHESTRATOR_TARGET`, `PI_SUBAGENT_RUN_ID`, `PI_SUBAGENT_CHILD_AGENT`, `PI_SUBAGENT_CHILD_INDEX` | Subagent bridge detection from pi-subagents |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Config | `~/.pi/agent/intercom/config.json` | ✅ Yes |
| Broker socket | Temp file (recreated on broker start) | ❌ No |
| Broker PID | `broker.pid` | ✅ Yes (detects stale PIDs) |
| Message history | In Pi session history | ✅ Yes (in session files) |
| Pending reply waiters | In-memory `replyWaiter` | ❌ No |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Broker not reachable | Exponential backoff reconnect |
| Broker spawn failure | 5 retries with stale-lock detection |
| Session not found | Error returned with available sessions list |
| Ask timeout | 10-minute hard timeout on `waitForReply()` |
| Concurrent asks | Single `replyWaiter` slot; subsequent asks rejected |
| Outbound send failure | `delivery_failed` broker message |
| Attachment delivery | Protocol supports attachments, but compose overlay is text-only |