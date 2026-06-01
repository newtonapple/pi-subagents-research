# Architecture: PanCodeInventory pi-superpower

**Package:** `@harrypan-12138/pi-superpower` v1.0.0 | **Author:** PanChongshi

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tools** | 8 tools via `pi.registerTool()`: `super_scout`, `super_librarian`, `super_think`, `super_plan`, `super_implement`, `super_review`, `super_debug`, `super_parallel` |
| **Commands** | `/super` — toggle superpowers mode on/off |
| **Lifecycle hook** | `before_agent_start` — injects/removes enforcement system prompt and toggles tool visibility based on `/super` state |

## Logging

- **No dedicated logging module** — No console.log, no file-based logger
- **Tool result stderr** — Captures child stderr and includes in `AgentRunResult`
- **Usage tracking** — Per-call token/cost stats returned in tool results

## UI / Rendering

| Component | Details |
|-----------|---------|
| **Tool call rendering** | Compact one-liner with colored agent-type label + truncated task preview via `renderCall()` |
| **Tool result rendering** | Two modes: collapsed (status + first 150 chars + usage stats) and expanded (full markdown + usage) via `renderResult()` |
| **Parallel rendering** | Aggregated per-agent status + total usage |
| **TUI components** | Uses `@earendil-works/pi-tui` Container, Text, Markdown, Spacer components; fetches markdown theme via `getMarkdownTheme()` |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **`child_process.spawn()`** — Each subagent spawns a full `pi` process via `pi --mode json -p --no-session`
- **No `child_process.fork()`** — No IPC channel
- **No in-process execution**

### Communication
- **JSON-mode streaming** — Child processes use `--mode json` and stream JSON events line-by-line
- **Stdout parsing** — `runner.ts` accumulates messages, usage stats, model info from JSON event stream
- **Temp file** — Agent system prompt written to temp file, passed via `--append-system-prompt`
- **Parallel pool** — Worker pool with configurable `maxConcurrency` (default 4, max 12 tasks)

### Lifecycle
- `index.ts` — 8 tool registrations, each calling `discoverAgents()` + `runAgent()` / `runParallel()`
- `runner.ts:runAgent()` — Resolves agent config, writes system prompt temp file, spawns child, streams JSON, accumulates results, cleans up temp files in `finally`
- `agents.ts` — Three-layer agent resolution (bundled → user → project)
- `runner.ts:runParallel()` — Uses worker pool, results collected by index (preserves order)

### Artifacts
- **Temp system prompt files** — Written to temp directory, cleaned up in `finally` block
- **No persistent files** — No session files, no JSONL logs, no state files produced

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Agent definitions | `agents/*.md`, `~/.pi/agent/agents/*.md`, `.pi/agents/*.md` | YAML frontmatter: name, description, tools, model, systemPrompt |
| Module-level state | `let superOn = false` | `/super` toggle toggles this boolean |
| Builtin models | Hardcoded in agent `.md` frontmatter | e.g. `deepseek-v4-flash`, `claude-opus-4-6`, `zai/glm-5.1` |
| Enforcement | `enforcement.ts` | SUPERPOWERS_ENFORCEMENT system prompt injected when Super mode is active |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Super mode toggle | In-memory `let superOn` | ❌ No (resets on session start) |
| Agent definitions | `.md` files | ✅ Yes |
| No persistent state | — | — |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Agent not found | Error returned with message about available agents |
| Model unavailable | Falls back to Pi's default model (silent degradation) |
| Subprocess crash | Detected via exit code; stderr captured in result |
| Temp file race | onUpdate callbacks fire based on subprocess timing |
| Missing model failover | No explicit failover; model hardcoded in agent frontmatter |