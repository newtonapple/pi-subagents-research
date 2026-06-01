# Architecture: pi-peer

**Package:** `@cryptolibertus/pi-peer` v0.24.0 | **Author:** CryptoLibertus

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tools** | `peer_list`, `peer_send`, `peer_get`, `peer_await`, `peer_progress`, `peer_context` via `pi.registerTool()` |
| **Commands** | `/peer` with 30+ subcommands: help, status, list, send, get, await, progress, goal, hive, swarm, factory, spawn, self-improve, etc. |
| **Lifecycle hooks** | `session_start` (create runtime, attach UI, idle watcher, goal board watcher, reconcile control), `agent_end` (update budget, schedule checks), `session_compact` (recapture budget), `session_shutdown` (stop children, watchers) |
| **Message renderer** | Custom `pi-peer` message type rendering |
| **Inter-peer protocol** | Envelope-based via `protocol.mjs`: types include hello, registry.query/update, message.send/response/cancel/event/error, approval.request/response, heartbeat, goodbye |

## Logging

- **Control ledger** — Durable JSONL at `.pi/peer-control-ledger.jsonl` via `control-ledger.mjs`
- **Message store** — `.pi/peer-messages.json` for message persistence
- **Goal store** — `.pi/peer-goals.json` for goal board state
- **Metrics** — Factory metrics derived from context + goal state
- **No console logging** — All state tracked via file persistence

## UI / Rendering

| Component | Details |
|-----------|---------|
| **Runtime status** | `status.mjs` — runtime status collection, doctor reports, UI formatting |
| **Tool results** | `tool-results.mjs` — format peer_list/send/get/await tool results |
| **Goal board** | No dedicated TUI overlay; goal state queryable via `/peer goal` |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **`child_process.spawn()`** — Headless child Pi processes via `process-spawn.mjs`
- **Peer subagents** — `subagents.mjs` manages subagent run lifecycle across peer sessions (records only, no pi-subagents dependency)
- **No in-process execution**

### Communication
- **Unix socket messaging** — `LocalPeerTransport` via descriptor files in `/tmp/pi-peer-coms/`
- **Envelope protocol** — Structured JSON envelopes with correlationId, causationId, hopCount, auth
- **Retry with dead-letter** — `comms.mjs` implements retry policy, dead-letter queue for failed messages
- **Inbound bridge** — `inbound-bridge.mjs` bridges inbound peer envelopes to Pi's sendMessage

### Lifecycle
- `runtime.mjs` — Creates PeerComms, LocalPeerTransport, InboundPromptBridge
- `comms.mjs` — Core message send/await/cancel, registry, transport dispatch, audit
- `extension-hive.mjs` — Hive/swarm runner: periodic scout dispatch, supervisor lifecycle
- `idle-watcher.mjs` — In-process idle polling: auto-compact, nudge, protocol offers
- `goal-board.mjs` — CRUD for goal events, scout suggestions, signal field, closure verification
- `command-center.mjs` — Mission facade, intent routing, factory linking

### Artifacts
- `.pi/peers.json` — Config and peer registry
- `.pi/peer-goals.json` — Goal board events
- `.pi/peer-messages.json` — Message state (resumable)
- `.pi/peer-control-ledger.jsonl` — Durable control-plane audit
- `.pi/factory/` — Factory run records
- `.pi/self-improve/` — Self-improvement state
- `/tmp/pi-peer-coms/` — Peer discovery descriptors (Unix sockets)

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Config file | `.pi/peers.json` | Peer config with env var overrides |
| Env vars | `PI_PEER_ID` | Set local peer identity |
| Auth | Per-peer shared-token HMAC (optional) | No auth by default |
| Max hops | `maxHopCount` in envelope | Prevents infinite routing loops |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Peer registry | `.pi/peers.json` | ✅ Yes |
| Goal board | `.pi/peer-goals.json` | ✅ Yes |
| Messages | `.pi/peer-messages.json` | ✅ Yes |
| Control ledger | `.pi/peer-control-ledger.jsonl` | ✅ Yes |
| Factory records | `.pi/factory/` | ✅ Yes |
| Self-improvement | `.pi/self-improve/` | ✅ Yes |
| Peer descriptors | `/tmp/pi-peer-coms/` | ❌ No (ephemeral, cleaned on restart) |
| Running children | In-memory | ❌ No |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Peer disconnected | Detected via heartbeat; message routed to dead-letter |
| Stale descriptor | PID check on startup; cleaned up |
| Message delivery failure | Retry with backoff, then dead-letter queue |
| Auth mismatch | Envelope rejected, error returned |
| Goal closure failure | Closure verification: must have votes, no objections, no active claims |
| Self-improvement | Bounded loops (100 max), no destructive commands allowed |