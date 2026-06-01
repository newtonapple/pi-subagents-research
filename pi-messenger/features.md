# Features: pi-messenger

## Core Messaging Features

| Feature | Status | Details |
|---------|--------|---------|
| Agent registration | ✅ | Auto-register on session start |
| Direct messaging | ✅ | Send/receive between agents |
| Broadcast | ✅ | Message all agents |
| Status/activity | ✅ | Live status, activity tracking |
| Agent listing | ✅ | Discover active agents |
| Feed | ✅ | Append-only JSONL activity feed |
| File reservations | ✅ | Prevent concurrent edits |
| Swarm coordination | ✅ | Claims, completions with advisory locks |

## Crew Orchestration Features

| Feature | Status | Details |
|---------|--------|---------|
| Plan management | ✅ | Full plan CRUD with planner agent |
| Task management | ✅ | Create, start, done, block, unblock, split, revise |
| Worker spawning | ✅ | Pi subprocess workers with agent config |
| Auto-review | ✅ | Reviewer checks each completed task |
| Plan syncing | ✅ | Analyst detects drift between plan and reality |
| Lobby workers | ✅ | Pre-spawned persistent agents |
| Live progress | ✅ | Real-time JSONL progress tracking |
| Autonomous mode | ✅ | Auto-continue to next work wave |
| Revision | ✅ | Task revision with revise-tree for cascading |

## Bundled Crew Agents

| Agent | Model | Purpose |
|-------|-------|---------|
| crew-planner | claude-opus-4-6 | Plan creation |
| crew-worker | claude-haiku-4-5 | Task execution |
| crew-reviewer | claude-opus-4-6 | Code review |
| crew-plan-sync | claude-haiku-4-5 | Drift detection |

## Configuration

| Feature | Status | Details |
|---------|--------|---------|
| 3-layer config | ✅ | Project > global > settings |
| Auto-registration | ✅ | Configurable paths |
| Scope-to-folder | ✅ | Only show agents in same project |
| Name themes | ✅ | Auto-generated agent names |
| Stuck detection | ✅ | Notify when agent is stuck |

## UI Features

| Feature | Status | Details |
|---------|--------|---------|
| TUI overlay | ✅ | Agents, Crew, DMs, All views |
| Session list | ✅ | Scrollable with agent details |
| Chat view | ✅ | Per-agent message history |
| Inline message rendering | ✅ | Boxed card for incoming messages |
| Crew dashboard | ✅ | Task and worker status |

## Unique Differentiators

| Feature | Only in pi-messenger? | Why unique |
|---------|----------------------|-----------|
| **File-based P2P mesh** | Yes | No server, daemon, or broker needed |
| **Crew orchestration with lobby workers** | Yes | Pre-spawned persistent agents + Pi subprocess workers |
| **Swarm coordination with file locking** | Yes | Advisory locks for claims with staleness detection |
| **Plan drift detection** | Yes | Plan-sync agent checks for drift between plan and reality |
| **Activity feed** | Yes | Append-only JSONL feed at project level |