# Features: pi-peer

## Core Features

| Feature | Status | Details |
|---------|--------|---------|
| Peer discovery | ✅ | Unix socket descriptors, repo-scoped |
| Peer send | ✅ | Prompt-first messaging with await/response |
| Peer list | ✅ | Discovered peers with capabilities |
| Peer get | ✅ | Inspect messages, conversations, peers, runtime |
| Peer await | ✅ | Blocking wait for response |
| Peer progress | ✅ | Report inbound task progress |

## Subagent Features

| Feature | Status | Details |
|---------|--------|---------|
| Subagent spawning | ✅ | Via `subagents.mjs` — spawn peer sessions |
| Subagent lifecycle | ✅ | Start, cancel, complete, track progress |
| Deadletter queue | ✅ | Failed messages routed to dead-letter |
| Control ledger | ✅ | Durable JSONL log of subagent events |
| Worktree hints | ✅ | Isolation hints for implementation peers |

## Coordination Features

| Feature | Status | Details |
|---------|--------|---------|
| Goal board | ✅ | Flat typed events (finding, proposal, claim, etc.) |
| Hive/swarm runner | ✅ | Periodic scout dispatch, supervisor loop |
| Task dispatch | ✅ | `/peer do` with intent routing |
| Goal linking | ✅ | Claim acquisition, work key dedup |
| Factory/verification | ✅ | Gate tracking, run/attempt lifecycle |
| Plan adversary review | ✅ | Checks plan for missing lanes before dispatch |
| Self-improvement | ✅ | Bounded recursive improvement scaffold |
| Session lifecycle | ✅ | Start/shutdown with reconciliation |

## Unique Differentiators

| Feature | Only in pi-peer? | Why unique |
|---------|-----------------|-----------|
| **Peer-to-peer subagent spawning** | Yes | Subagents run across separate Pi sessions |
| **Goal board coordination** | Yes | Flat typed events, no central planner |
| **Hive/swarm coordination** | Yes | Self-organizing agent teams |
| **Peer discovery via Unix sockets** | Yes | Local machine, repo-scoped, auto-cleanup |
| **Sender with retry/dead-letter** | Yes | Persistent messaging with audit |
| **Factory/verification gates** | Yes | Record-and-recommend test gating |
| **Self-improvement scaffold** | Yes | Constitution, goals, experiments with eval |