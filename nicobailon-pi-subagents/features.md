# Features: nicobailon-pi-subagents

## Core Subagent Features

| Feature | Status | Details |
|---------|--------|---------|
| Single agent spawn | ✅ | `subagent({ agent, task })` |
| Parallel spawn | ✅ | `subagent({ tasks: [...] })` with configurable concurrency |
| Chain spawn | ✅ | `subagent({ chain: [...] })` with template variables |
| Background spawn | ✅ | Async execution with file watchers |
| Foreground spawn | ✅ | Blocking synchronous execution |
| Saved workflows | ✅ | `.chain.md` and `.chain.json` reusable chain definitions |
| Clarification TUI | ✅ | Interactive parameter preview/edit before execution |

## Builtin Agents

| Agent | Purpose |
|-------|---------|
| **scout** | Fast codebase recon → writes `context.md` |
| **planner** | Creates implementation plans → writes `plan.md` |
| **worker** | Single writer thread, implementation execution |
| **reviewer** | Code/plan review specialist, can fix code |
| **oracle** | Decision-consistency advisory, drift detection |
| **delegate** | Generic lightweight delegate |
| **researcher** | Web research → writes `research.md` |
| **context-builder** | Generates structured context + meta-prompt |

## Context & Control Features

| Feature | Status | Details |
|---------|--------|---------|
| Fresh context mode | ✅ | Clean child, no inherited history |
| Forked context mode | ✅ | Branched child inherits parent conversation |
| Subagent control | ✅ | Attention tracking, long-running detection |
| Soft interrupt | ✅ | Pause child, resume to continue |
| Acceptance policy | ✅ | 6 levels with evidence/verify/review gates |
| Dynamic fanout | ✅ | Expand structured output into parallel tasks |
| Worktree isolation | ✅ | Git worktrees per task |

## Chain Features

| Feature | Status | Details |
|---------|--------|---------|
| Sequential pipeline | ✅ | `chain: [{agent, task}, ...]` |
| Template variables | ✅ | `{task}`, `{previous}`, `{chain_dir}`, `{outputs.name}` |
| Parallel chain steps | ✅ | Fan-out within chain |
| Dynamic fanout in chains | ✅ | Expand+collect from structured output |
| Saved chain definitions | ✅ | `.chain.md` and `.chain.json` files |
| Chain clarification | ✅ | Preview/edit parameters via TUI |

## Integration Features

| Feature | Status | Details |
|---------|--------|---------|
| Intercom bridge | ✅ | Optional pi-intercom coordination |
| Prompt workflow templates | ✅ | 8 bundled patterns |
| Skill injection | ✅ | Skills loaded into subagents |
| Agent/chain CRUD | ✅ | Create, update, delete agents and chains |
| Run history | ✅ | Session recording |
| Async job tracking | ✅ | Polling and file watcher based |

## UI & Rendering

| Feature | Status | Details |
|---------|--------|---------|
| Async job widget | ✅ | Live widget showing background sessions |
| Completion notifications | ✅ | Notifications on background completion |
| Diagnostic report | ✅ | `/subagents-doctor` |
| Result rendering | ✅ | Structured output display |

## Security & Constraints

| Feature | Status | Details |
|---------|--------|---------|
| Depth limit | ✅ | Default nesting: 2 |
| Child-safe boundary | ✅ | Children don't inherit subagent tool |
| Context filtering | ✅ | Strips orchestration instructions from inherited history |
| Tool allowlist per agent | ✅ | Restricted tool sets