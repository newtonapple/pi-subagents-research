# Architecture: pi-boomerang

**Package:** `pi-boomerang` v0.6.6 | **Author:** Nico Bailon

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tool** | `boomerang({ task })` — agent-callable, disabled by default (enable via `/boomerang tool on`) |
| **Commands** | `/boomerang` (task execution), `/boomerang-cancel` (abort) |
| **Shortcut** | `Ctrl+Alt+B` — toggle auto-boomerang mode |
| **Lifecycle hooks** | `input` (auto-mode capture), `before_agent_start` (inject instructions), `agent_end` (trigger summarization), `session_before_tree` (generate summary), `session_before_compact` (prevent double-summarization), `session_start`/`session_shutdown` (reset state) |
| **Hidden handoff** | `pi.sendMessage({ customType: "boomerang-handoff" })` with `triggerTurn: true, display: false` |

## Logging

- **No dedicated logging module** — No file-based logger
- **Global flag** — `globalThis.__boomerangCollapseInProgress` signals to other extensions
- **Config persistence** — `~/.pi/agent/boomerang.json` for tool state

## UI / Rendering

- **Status indicator** — `updateStatus(ctx)` sets UI status
- **Tool panel** — `keepBoomerangExpanded(ctx)` keeps tools panel expanded
- **No custom TUI overlay** — No widget, no dashboard, no overlay

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **No subagent spawning** — This extension does NOT spawn child Pi processes
- **Context summarization via `/tree`** — Uses Pi's built-in `navigateTree()` to collapse conversation history
- **Two summary paths**: `navigateTree()` (preferred) vs `branchWithSummary()` + deferred `/reload` (fallback)

### Communication
- **`pi.sendUserMessage()`** — Sends task as user message to current session
- **`pi.sendMessage({ customType })`** — Hidden custom message with summary
- **`commandCtx.navigateTree()`** — Uses Pi's navigation system for context collapse

### Lifecycle
- Closure-scoped state: `boomerangActive`, `pendingCollapse`, `chainState`, `rethrowState`
- `sessionGeneration` counter + stale-generation checks for callback safety
- `startTask()` → `pi.sendUserMessage()` → `before_agent_start` (inject) → `agent_end` (trigger collapse) → `session_before_tree` (generate) → `triggerHiddenOrchestratorHandoff()`
- Chain steps: `agent_end` fires next step via `executeChainStep()`
- Rethrow loop: `runRethrowLoop()` iterates passes with summaries between

### Artifacts
- `~/.pi/agent/boomerang.json` — Tool state persistence
- **No temp files produced** — All work done via in-process hooks and Pi's tree navigation

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Tool state | `~/.pi/agent/boomerang.json` | `toolEnabled`, `toolGuidance` |
| Env vars | None | No env var configuration |
| Prompt templates | `.pi/prompts/<name>.md`, `~/.pi/agent/prompts/<name>.md` | Frontmatter: model, skill, thinking |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Tool config | `~/.pi/agent/boomerang.json` | ✅ Yes |
| Running state | Closure-scoped variables | ❌ No (resets on session start) |
| Anchor state | In-memory | ❌ No |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Empty task | Error returned ("Task cannot be empty") |
| Busy agent | Error returned ("Boomerang already active") |
| Chain parse failure | Malformed chain returns error with expected format |
| Template not found | Error returned with available templates |
| Model not found | Falls back to current model silently |
| Config file error | Error surfaced as notification, not crash |
| Stale callback | `staleGeneration` check prevents double callback |