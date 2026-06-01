# Architecture: pi-messenger

**Package:** `pi-messenger` v0.14.1 | **Author:** Nico Bailon

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tool** | `pi_messenger` — 40+ parameter schema: actions for coordination (join, leave, send, broadcast), crew (plan, work, review, sync), tasks (create, start, done, block, split), swarm (claim, unclaim, complete), config |
| **Commands** | `/messenger` — opens chat/crew overlay TUI |
| **Message renderer** | `pi.registerMessageRenderer("agent_message")` — renders incoming agent messages |
| **Lifecycle hooks** | `session_start` (auto-registration, watcher start), `session_tree` (restore state), `session_shutdown` (unregister, shutdown workers), `tool_call` (activity tracking, reservation enforcement), `tool_result` (activity tracking, auto-status), `turn_end` (pending messages, lobby), `agent_end` (autonomous continuation) — 7 hooks |
| **Skills** | `pi-messenger-crew/SKILL.md` — auto-loaded crew skill |
| **File-based messaging** | JSON files in `~/.pi/agent/messenger/registry/` and `inbox/` |

## Logging

- **Activity feed** — Append-only JSONL at `<cwd>/.pi/messenger/feed.jsonl`; event types: join, leave, reserve, release, message, commit, test, edit, task.*, plan.*, stuck |
- **Feed retention** — Configurable retention policy
- **No console logging** — All activity tracked via feed

## UI / Rendering

| Component | Details |
|-----------|---------|
| **Main Overlay** | `overlay.ts` — Tab-based TUI: Agents, Crew, individual DMs, All view |
| **Chat History** | Per-sender message history in `MessengerState.chatHistory` |
| **Crew Dashboard** | Task status, worker state, progress display |
| **Message Rendering** | Inline boxed card for incoming messages |
| **Background mode** | Snapshots state to steer messages when overlay is not shown |
| **Status bar** | Shows peer count: `msg: SwiftRaven (2 peers)` |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **`child_process.spawn()`** — Crew workers spawned as `pi --mode json` subprocesses
- **Lobby workers** — Pre-spawned persistent agents via `crew/lobby.ts`
- **No `child_process.fork()`** — No IPC channel

### Communication
- **File-based inbox** — Messages written as JSON files to target agent's inbox directory
- **`fs.watch()`** — Inbox watcher with retry logic, exponential backoff (max 5 retries), debounce timer
- **Stdout parsing** — Worker subprocesses stream JSONL output; progress tracked via `crew/live-progress.ts`
- **Steer delivery** — `pi.sendMessage({ deliverAs: "steer", triggerTurn: true })` for incoming messages

### Lifecycle
- `crew/index.ts` — Action router maps action strings to handler modules
- `crew/spawn.ts` — `spawnWorkersForReadyTasks()`: checks lobby workers first, spawns new if none available
- `crew/agents.ts` — Agent lifecycle: spawn, monitor, shutdown all workers
- `crew/state.ts` — Autonomous/planning state machines (in-memory + session-tree persistence)
- `crew/live-progress.ts` — Real-time JSONL subscription for worker progress
- `crew/registry.ts` — Agent registry for spawned workers
- `crew/lobby.ts` — Lobby worker pool management (pre-spawned persistent workers)
- Autonomous continue guard — Prevents infinite loops after 3 identical repeat attempts without progress

### Artifacts
- `~/.pi/agent/messenger/registry/<AgentName>.json` — Agent registrations
- `~/.pi/agent/messenger/inbox/<AgentName>/` — Message inboxes (JSON files per message)
- `~/.pi/agent/messenger/claims.json` — Swarm task claims
- `~/.pi/agent/messenger/completions.json` — Swarm task completions
- `~/.pi/agent/messenger/swarm.lock` — Advisory lock
- `<cwd>/.pi/messenger/feed.jsonl` — Activity feed
- `<cwd>/.pi/messenger/crew/` — Plan, tasks, progress, agent overrides

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Lowest priority | `~/.pi/agent/settings.json` → `messenger` key | Auto-register, name theme, stuck threshold |
| Middle priority | `~/.pi/agent/pi-messenger.json` | Extension-specific global config |
| Highest priority | `<project>/.pi/pi-messenger.json` | Project-scoped config |
| Crew config | `<project>/.pi/messenger/crew/config.json` | Crew-specific overrides |
| Agent files | `crew/agents/*.md`, user/project overrides | YAML frontmatter: model, tools, skills |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Agent registry | `~/.pi/agent/messenger/registry/*.json` | ✅ Yes (stale PIDs cleaned on read) |
| Inbox messages | `~/.pi/agent/messenger/inbox/**/*.json` | ✅ Yes |
| Swarm claims | `~/.pi/agent/messenger/claims.json` | ✅ Yes |
| Swarm completions | `~/.pi/agent/messenger/completions.json` | ✅ Yes |
| Activity feed | `<cwd>/.pi/messenger/feed.jsonl` | ✅ Yes |
| Crew plan/tasks | `<cwd>/.pi/messenger/crew/` | ✅ Yes |
| Autonomous state | Session tree entries | ✅ Yes |
| Running workers | In-memory via `crew/registry.ts` | ❌ No |
| Inbox watcher | In-memory fs.watch handle | ❌ No |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Stale registration | PID check via `process.kill(pid, 0)`, cleaned on registry read |
| Stale swarm claim | 10s staleness + process-alive check, retry 50× at 100ms |
| Inbox watcher failure | Retry with exponential backoff (max 5) |
| Undeliverable message | Deleted after max retries to prevent infinite loops |
| Worker stuck | Configurable stuckThreshold + stuckNotify |
| Autonomous loop guard | 3 identical repeat attempts without progress → stop |
| Concurrent worker ceiling | Hard cap: 10 concurrent workers |