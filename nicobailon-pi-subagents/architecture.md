# Architecture: nicobailon-pi-subagents

## Overview

**Package:** `pi-subagents` v0.26.0 | **Author:** Nico Bailon | **Type:** Standalone delegation-focused subagent runtime

A plain-language delegation-focused subagent extension. Designed so users can delegate work to subagents without needing to create agent files or learn slash commands. Features reviewer, oracle, scout, worker, planner agents with parallel execution, review loops, saved workflows, and intercom bridge support.

## Architecture Pattern

### Parent-Orchestrated Hierarchy

```
┌─────────────────────────────────────┐
│        Pi Parent Session            │
│   (orchestrator, decision-maker)    │
├─────────────────────────────────────┤
│  subagent() tool / slash commands   │
│  async job tracker                  │
│  result watcher                     │
│  intercom bridge                    │
│  control/attention system           │
│  clarification TUI                  │
├─────────────────────────────────────┤
│  v  spawns child Pi processes       │
├─────────────────────────────────────┤
│  ┌─────┐ ┌─────┐ ┌──────────┐      │
│  │agent│ │agent│ │parallel  │      │
│  │     │ │     │ │  tasks   │      │
│  └─────┘ └─────┘ └──────────┘      │
│  chain: sequential steps           │
│  async: background execution       │
│  fresh / fork context modes        │
└─────────────────────────────────────┘
```

### Key Integration Points

| Surface | Details |
|---------|---------|
| **Tool** | `subagent(...)` — single, parallel, chain, management, control, diagnostics |
| **Commands** | `/run`, `/chain`, `/parallel`, `/run-chain`, `/subagents-doctor` |
| **Lifecycle hooks** | Session start/shutdown, async watchers, artifact cleanup |
| **Skills** | `pi-subagents/SKILL.md` for agent guidance |
| **Prompts** | `prompts/*.md` for repeatable agent orchestration patterns |

### Core Source Modules

**Execution Engine (`src/runs/`):**
- `foreground/subagent-executor.ts` (~2,500 lines) — Central execution engine handling all run modes
- `foreground/execution.ts` — Single agent spawn
- `foreground/chain-execution.ts` — Sequential chain execution
- `background/async-execution.ts` — Detached background processes
- `background/async-job-tracker.ts` — Tracks running/finished jobs
- `shared/pi-spawn.ts` — Child process creation
- `shared/pi-args.ts` — CLI argument construction

**Agent System (`src/agents/`):**
- `agents.ts` — Agent discovery from 3 sources (builtin/user/project)
- `frontmatter.ts` — YAML frontmatter parser
- `chain-serializer.ts` — Chain definition files (.chain.md, .chain.json)
- `agent-management.ts` — CRUD for agents and chains

**Intercom Bridge (`src/intercom/`):**
- `intercom-bridge.ts` — Coordinates with pi-intercom for child↔parent messaging
- `result-intercom.ts` — Grouped intercom delivery of results

**Slash Commands (`src/slash/`):**
- Bridge between `/run` etc. and executor

### Builtin Agents

| Agent | Context | Tools |
|-------|---------|-------|
| **scout** | fresh (low thinking) | read,grep,find,ls,bash,write,intercom |
| **planner** | fork (high thinking) | read,grep,find,ls,write,intercom |
| **worker** | fork (high thinking) | full tools + contact_supervisor |
| **reviewer** | fresh (high thinking) | read,grep,find,ls,bash,edit,write,intercom |
| **oracle** | fork (high thinking) | read,grep,find,ls,bash,intercom |
| **delegate** | fresh (inherits model) | full tools + contact_supervisor |
| **researcher** | fresh (medium thinking) | read,write,web_search,fetch_content |
| **context-builder** | fresh (medium thinking) | read,grep,find,ls,bash,write,web_search,intercom |

### Context Modes

| Mode | Description |
|------|-------------|
| `fresh` | Clean child with no inherited history |
| `fork` | Branched child inheriting parent conversation |

### Subagent Control System

- **Attention tracking** — `needs_attention` after idle threshold
- **Active long running** — Notices after elapsed time/turns/tokens
- **Soft interrupt** — Pauses child; resume to continue

### Acceptance Policy

Levels: auto, none, attested, checked, verified, reviewed. Supports evidence gates, verify commands, review gates, and acceptance contracts per run.

### Dynamic Fanout

`expand` from structured output → parallel children → `collect` results. JSON Pointer-based item extraction.

### Prompt Workflows (8 bundled)

Patterns include: `parallel-review`, `review-loop`, `parallel-research`, `parallel-context-build`, `parallel-handoff-plan`, `gather-context-and-clarify`, `parallel-cleanup`