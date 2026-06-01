# Architecture: coctostan-pi-superpowers-plus

**Package:** `pi-superpowers-plus` v0.4.1 | **Author:** coctostan

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tools** | `plan_tracker` (task progress), `subagent` (dispatch), `workflow_reference` (TDD/debug reference) |
| **Commands** | `/workflow-reset`, `/workflow-next <phase> [path]` |
| **Lifecycle hooks** | `input` (skill detection, skip gate), `tool_call` (TDD violations, verification gate, branch safety), `tool_result` (warning injection, test parsing), `agent_end` (boundary prompts) |
| **Skills** | 12 `SKILL.md` files in `skills/` directory auto-discovered |
| **Extensions** | 3 extensions registered in package.json: `plan-tracker.ts`, `workflow-monitor.ts`, `subagent/index.ts` |

## Logging

- **File-based logger** — `extensions/logging.ts`: rotates at 5MB, truncates messages at 10KB, writes to `~/.pi/logs/superpowers-plus.log`
- **Debug mode** — Enabled via `PI_SUPERPOWERS_DEBUG` env var
- **State snapshots** — Written to `pi.appendEntry()` and `.pi/superpowers-state.json`

## UI / Rendering

| Component | Details |
|-----------|---------|
| **Plan Tracker Widget** | TUI widget showing task list: `Tasks: ✓✓→○○ (2/5) Task 3` |
| **Workflow phase strip** | Shows current workflow phase in TUI via `updateWidget()` |
| **Boundary prompts** | Interactive user dialog at phase transitions: "Next step", "Fresh session", "Skip", "Discuss" |
| **Warning escalation dialog** | Interactive dialog after ≥2 process/practice violations |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **`child_process.spawn()`** — Spawns `pi --mode json -p --no-session` processes per agent
- **No in-process execution**
- **No `child_process.fork()`**

### Communication
- **JSON-mode streaming** — Child processes stream JSON output to stdout
- **Stdout parsing** — Structured output includes filesChanged, testsRan, tddViolations
- **Temp file** — Agent system prompt written to temp file

### Lifecycle
- `extensions/subagent/index.ts` — Single agent `runSingleAgent()`, parallel `mapWithConcurrencyLimit()` (default 6), chain mode
- `agents.ts` — Agent discovery from bundled → user → project
- `concurrency.ts` — Semaphore-based limiter (configurable via `PI_SUBAGENT_CONCURRENCY`)
- `env.ts` — Filtered environment (whitelist-based) for security
- `lifecycle.ts` — ProcessTracker kills all children on parent exit
- `timeout.ts` — Inactivity timeout (120s) + absolute timeout (10min default, configurable)

### Artifacts
- **No persistent output files** — Results returned inline
- **Settings file** — `.pi/superpowers-state.json` for workflow monitor state
- **Log file** — `~/.pi/logs/superpowers-plus.log`

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Settings | `.pi/superpowers-state.json` | Workflow phase, TDD state, debug state, verification state |
| Env vars | `PI_SUPERPOWERS_DEBUG`, `PI_SUBAGENT_CONCURRENCY`, `PI_SUBAGENT_TIMEOUT_MS`, `PI_SUBAGENT_ENV_PASSTHROUGH` | Debug, concurrency, timeout, env passthrough |
| Agent files | `agents/*.md`, `~/.pi/agent/agents/*.md`, `.pi/agents/*.md` | Agent definitions with YAML frontmatter |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Workflow state | `.pi/superpowers-state.json` + `pi.appendEntry()` | ✅ Yes |
| TDD state | In-memory + state file | ✅ Yes |
| Debug state | In-memory + state file | ✅ Yes |
| Plan tracker | Session `details` property | ✅ Yes (branch-safe) |
| Logs | `~/.pi/logs/superpowers-plus.log` | ✅ Yes |
| Running subagents | In-memory ProcessTracker | ❌ No |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| TDD violation | Warning injected into tool result text (advisory, not blocking) |
| Debug violation | Warning with root-cause-before-fix enforcement |
| Verification gate | Interactive prompt when commit/push/PR without verification |
| Violation escalation | Dialog after ≥2 violations in session |
| Skip gate | Interactive confirmation when agent skips workflow phases |
| Headless mode | Interactive gates silently skipped when `ctx.hasUI` is false |
| File-based state staleness | Reconstructed from session branch on session events |