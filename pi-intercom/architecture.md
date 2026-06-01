# Architecture: pi-intercom

## Overview

**Package:** `pi-intercom` v0.6.0 | **Author:** Nico Bailon | **Type:** 1:1 inter-session messaging (subagent-adjacent)

1:1 messaging between Pi sessions via a local broker process. Provides inter-process communication infrastructure that subagents can use for child-to-parent messaging. Integrates with nicobailon-pi-subagents via a `contact_supervisor` tool.

## Architecture Pattern

### Hub-and-Spoke via Local Broker

```
Pi Session A ────┐                    ┌──── Pi Session B
 (IntercomClient) │                   │    (IntercomClient)
                  ▼                   ▼
           ┌──────────────────────────────┐
           │   Intercom Broker            │
           │  (net.Server, Unix socket)   │
           │  - Session registry          │
           │  - Message router            │
           │  - Presence broadcast        │
           │  - Auto-shutdown (5s idle)   │
           └──────────────────────────────┘
```

### Key Design Characteristics

- **Same-machine only** — Unix sockets (macOS/Linux) or Windows named pipes
- **Auto-spawned broker** — No daemon to manage; file lock prevents duplicates
- **Length-prefixed JSON protocol** — 4-byte big-endian length + UTF-8 JSON
- **Lifecycle-driven connection** — Connects on session_start, disconnects on shutdown

### Tools

| Tool | Purpose |
|------|---------|
| `intercom` | List, send, ask, reply, pending, status |
| `contact_supervisor` | Conditional — only in subagent child sessions |

### Lifecycle Hooks

10 hooks: session_start, session_shutdown, turn_start, turn_end, agent_start, agent_end, tool_execution_start/end, model_select. Plus custom event subscriptions for subagent control/result routing.