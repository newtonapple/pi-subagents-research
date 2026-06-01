# Architecture: pi-messenger

## Overview

**Package:** `pi-messenger` v0.14.1 | **Author:** Nico Bailon | **Type:** Inter-agent messaging + crew coordination

File-based peer-to-peer agent coordination mesh. Agents communicate by writing JSON files to a shared registry and inbox directory. Supports direct messaging, crew orchestration (plan → work → review → revise), swarm coordination, and activity feeds. No server or daemon needed.

## Architecture Pattern

### File-Based Peer-to-Peer Mesh

```
~/.pi/agent/messenger/
  registry/<AgentName>.json    — Registration with PID, cwd, model
  inbox/<AgentName>/           — Message inboxes (JSON files)
  claims.json                  — Swarm task claims
  completions.json             — Swarm task completions
  swarm.lock                   — Advisory file lock

<project>/.pi/messenger/
  feed.jsonl                   — Append-only activity feed
  crew/
    config.json                — Crew config
    plan.json                  — Current plan
    tasks.json                 — All tasks
    task-progress/             — Per-task logs
    agents/                    — Project agent overrides
    skills/                    — Project skills
```

### Lifecycle Integration

| Hook | Purpose |
|------|---------|
| `session_start` | Auto-registration, state restoration, watcher start |
| `session_tree` | Restore autonomous/planning state |
| `session_shutdown` | Unregister, stop watcher, shutdown workers |
| `tool_call` | Activity tracking, reservation enforcement |
| `tool_result` | Activity tracking, auto-status generation |
| `turn_end` | Pending message processing, lobby keepalive |
| `agent_end` | Autonomous continuation logic |

### Crew Subsystem (22 files)

Workers spawned as `pi --mode json` subprocesses with agent `.md` config. Communication via inbox messages. Lobby workers pre-spawned persistent agents. Automonous mode triggers next work wave on completion.