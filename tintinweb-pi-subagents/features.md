# Features: tintinweb-pi-subagents

## Core Subagent Features

| Feature | Status | Details |
|---------|--------|---------|
| Single agent spawn | ✅ | `Agent({ task })` spawns one child |
| Parallel spawn | ✅ | Multiple concurrent background agents with configurable concurrency |
| Chain spawn | ✅ | Sequential execution with {previous} placeholder |
| Background spawn | ✅ | Fire-and-forget with notification |
| Foreground spawn | ✅ | Blocking parent until completion |
| Mid-run steering | ✅ | `steer_subagent()` injects messages into running agents |
| Session resume | ✅ | Resume completed agents preserving conversation context |
| Graceful turn limits | ✅ | "Wrap up" warning → grace turns → hard abort |

## Agent Management

| Feature | Status | Details |
|---------|--------|---------|
| Builtin agent types | ✅ | general-purpose, Explore, Plan |
| Custom agent types | ✅ | `.pi/agents/*.md` with YAML frontmatter (17 fields) |
| Agent discovery | ✅ | Project → user → builtin directories |
| Agent ejection | ✅ | Export builtin as editable `.md` |
| Model resolution | ✅ | Exact + fuzzy matching ("haiku" → claude-haiku-4-5) |
| Model scope enforcement | ✅ | Validate against enabled list |
| Tool allow/deny per agent | ✅ | `disallowed_tools` denylist |
| Skill preloading | ✅ | 5 discovery roots, symlink protection |
| Context modes | ✅ | fresh (isolated) / append (parent twin) / replace (full prompt) |

## Scheduling

| Feature | Status | Details |
|---------|--------|---------|
| Cron scheduling | ✅ | 6-field cron expressions |
| Interval scheduling | ✅ | `5m`, `1h`, `30s`, `2d` |
| One-shot delay | ✅ | Relative or absolute ISO timestamp |
| Session-scoped schedules | ✅ | Reset on `/new` |

## Persistence & Storage

| Feature | Status | Details |
|---------|--------|---------|
| Persistent settings | ✅ | Global + project JSON files |
| Persistent agent memory | ✅ | 3 scopes (user/project/local) |
| Run history | ✅ | Via `pi.appendEntry("subagents:record")` |
| Output transcripts | ✅ | JSONL output files |

## Integration & Extensibility

| Feature | Status | Details |
|---------|--------|---------|
| Event bus | ✅ | 10+ lifecycle events |
| Cross-extension RPC | ✅ | ping/spawn/stop protocol |
| Global registry singleton | ✅ | `Symbol.for("pi-subagents:manager")` |
| Worktree isolation | ✅ | Git worktree per agent |
| Context compaction awareness | ✅ | Tracks lifetime tokens across compaction |

## UI & Rendering

| Feature | Status | Details |
|---------|--------|---------|
| Live TUI widget | ✅ | Animated spinner, per-agent stats, auto-collapse |
| Conversation viewer | ✅ | Full session scroll with pause-on-scroll-up |
| Schedule menu | ✅ | List + cancel with confirm |
| Token/cost display | ✅ | Context %, tokens, compacted count |
| Tool call rendering | ✅ | Progress streaming in widget |
| Completion notifications | ✅ | Themed with status icons and stats |

## Unique Differentiators

| Feature | Only in tintinweb? | Why unique |
|---------|-------------------|-----------|
| **Mid-run steering** | Yes | No other extension allows injecting messages into a running agent mid-turn |
| **Scheduling (cron/interval)** | Yes | Only extension with persistent subagent scheduling |
| **Agent ejection** | Yes | Export built-in agent as editable `.md` file |
| **Persistent agent memory** | Yes | Three-scope memory system with frontmatter |
| **Cross-extension RPC** | Yes | Event bus + RPC protocol for inter-extension communication |
| **Event bus** | Yes | Typed lifecycle events other extensions can react to |
| **Symlink protection** | Yes | Rejects symlinks at every layer (intentional) |
| **Context compaction awareness** | Yes | Tracks lifetimes and handles compaction events |
| **PID-locked schedule store** | Yes | Survives crashes without corruption |
| **Graceful max_turns state machine** | Yes | Soft → grace → abort with status differentiation |