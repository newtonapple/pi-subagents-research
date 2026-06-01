# Features: pi-superagents

## Core Subagent Features

| Feature | Status | Details |
|---------|--------|---------|
| Single agent spawn | ✅ | `subagent({ agent, task })` |
| Parallel spawn | ✅ | `mapConcurrent` with max 8 |
| Chain spawn | ✅ | Sequential execution within Superpowers workflow |
| Background spawn | ✅ | Async runs with notification |
| Foreground spawn | ✅ | Blocking synchronous execution |
| Worktree isolation | ✅ | Opt-in git worktrees for parallel tasks |

## Superpowers Workflow

| Feature | Status | Details |
|---------|--------|---------|
| Brainstorm → Plan → Implement → Review → Debug | ✅ | Full Superpowers methodology |
| Slash commands | ✅ | `/sp-brainstorm`, `/sp-plan`, `/sp-implement`, `/sp-settings`, `/subagents-status` |
| Model tiers | ✅ | cheap/balanced/max with thinking config per tier |
| Skill injection | ✅ | Publish/resolve skills into subagents |
| Lifecycle skills | ✅ | Verification, review-feedback, branch finishing |
| Plannotator integration | ✅ | Optional event bridge for browser-based review |
| Workflow profiles | ✅ | tdd, direct, subagents, no-subagents, full, lean, --fork |

## Agent System

| Feature | Status | Details |
|---------|--------|---------|
| Builtin agents | ✅ | 9 agents (3 entrypoints + 6 roles) |
| Custom agents | ✅ | Markdown agent files with YAML frontmatter |
| Agent discovery | ✅ | Three-layer (builtin → user → project) |
| Model selection per agent | ✅ | Per-agent model config |
| Thinking level per agent | ✅ | Per-agent reasoning level |
| Tool allow/deny per agent | ✅ | Tool policy by role |
| Skill preloading | ✅ | Lifecycle skills injected into entrypoint agents |

## UI & Rendering

| Feature | Status | Details |
|---------|--------|---------|
| Subagent status overlay | ✅ | `/subagents-status` with Ctrl+Alt+S shortcut |
| Settings overlay | ✅ | `/sp-settings` with model picker, type-to-search |
| Run history | ✅ | Persisted at `~/.pi/agent/run-history.jsonl` |
| Progress streaming | ✅ | Real-time JSONL streaming from child processes |
| Agent output streaming | ✅ | Live output in parent chat |

## Unique Differentiators

| Feature | Only in pi-superagents? | Why unique |
|---------|------------------------|-----------|
| **Superpowers methodology** | Yes | Full brainstorm→plan→implement→review→debug workflow implemented as subagent roles |
| **Model tiers with config** | Yes | cheap/balanced/max abstract tiers with UI-based model picker |
| **Plannotator integration** | Yes | Optional browser-based spec/plan review bridge |
| **Hidden contract pattern** | Yes | Full root-session contract delivered as hidden custom message |
| **Lifecycle sidecars** | Yes | Atomic `.exit` files for child→parent signals (done/ping) |
| **Bounded roles** | Yes | Role agents explicitly prevented from delegating further |