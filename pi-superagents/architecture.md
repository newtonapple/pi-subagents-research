# Architecture: pi-superagents

**Package:** `@teelicht/pi-superagents` v0.9.1 | **Author:** Thomas Lichtenecker

## Communication Channels

| Channel | Details |
|---------|---------|
| **Tools** | `subagent` (delegate to role agents), `subagent_done` (child lifecycle), `caller_ping` (child→parent help), `superpowers_plan_review`, `superpowers_spec_review` (Plannotator bridge) |
| **Commands** | `/sp-brainstorm`, `/sp-plan`, `/sp-implement`, `/subagents-status` (Ctrl+Alt+S), `/sp-settings` |
| **Lifecycle hooks** | `before_agent_start` (inject hidden contract + skill entry dispatch), `input` (intercept `/skill:` commands for Superpowers redirection) |
| **Skill injection** | `pi.skills` in package.json agents load lifecycle skills (verification, review-feedback, branch finishing) |
| **Plannotator integration** | Optional event bridge for browser-based spec/plan review and approval |
| **Message renderers** | Custom tool call/result renderers with colored agent-type labels |

## Logging

- **Run history** — Persisted JSONL at `~/.pi/agent/run-history.jsonl` via `run-history.ts`
- **Artifact files** — Child stdout streamed to JSONL artifacts at configurable paths
- **No structured logging module** — No console logging or file-based event logger
- **Settings diagnostics** — `config-validation.ts` for config diagnostics

## UI / Rendering

| Component | Details |
|-----------|---------|
| **Subagent Status Overlay** | `src/ui/subagents-status.ts` — Auto-refreshing component showing active and recent runs with model, thinking, skills, and duration |
| **Settings Overlay** | `src/ui/sp-settings.ts` — Interactive settings with model picker (type-to-search), tier config, command behavior toggles |
| **Tool Result Rendering** | `src/ui/render.ts` — Renders subagent tool results with expandable output |
| **Subagent Result Lines** | `src/ui/subagent-result-lines.ts` — Formatting helpers for result display |

## Subagent / Child Process Model

### Fork vs Spawn vs Thread
- **`child_process.spawn()`** — Each subagent spawns a separate `pi` process via `child-runner.ts` using `--mode json -p`
- **No in-process execution** — All role agents are separate OS processes
- **No `child_process.fork()`** — No IPC channel

### Communication
- **JSONL streaming** — Child processes stream JSONL events: `tool_execution_start`, `tool_execution_end`, `message_end`
- **Stdout parsing** — `child-runner.ts` accumulates messages, tracks usage/progress/model from stream
- **Sidecar files** — Atomic `.exit` sidecar files for child→parent signals (done/ping)
- **Packet files** — Non-fork children get a packet file (task brief + agent config) cleaned up after execution

### Lifecycle
- `subagent-executor.ts` — Central orchestrator: routes single vs parallel requests, builds execution plans, launches children, aggregates results
- `execution-planner.ts` — Creates `PlannedChildRun` objects with task delivery decisions (fork vs artifact packets)
- `session-mode.ts` — Resolves session modes: standalone, lineage-only, fork
- `pi-spawn.ts` — Resolves `pi` command from PATH
- `result-delivery.ts` — Delivery store with ownership, join, and completion envelope
- `lifecycle-signals.ts` — Atomic sidecar file writes/reads for lifecycle signals
- Confirmation prompt for project-local agents

### Artifacts
- **Packet files** — Temp files with task brief + agent config, cleaned up after execution
- **Session files** — Fork session JSONL (inherited parent branch)
- **Run history** — `~/.pi/agent/run-history.jsonl`
- **Sidecar files** — `.exit` files for done/ping lifecycle signals
- **Artifact files** — Configurable path via `artifacts.ts`

## Configuration

| Source | Path | Details |
|--------|------|---------|
| Settings | `~/.pi/agent/superagents/settings.json` | Model tiers, thinking levels, command behavior |
| Agent definitions | `agents/*.md`, `~/.pi/agent/agents/*.md`, `.pi/agents/*.md` | YAML frontmatter: model tier, tools, skills, session mode |
| Config store | In-memory `config-store.ts` with config gate validation and live reload |
| Workflow profile | Per-command profile (tdd, direct, subagents, no-subagents, full, lean, --fork) parsed by `workflow-profile.ts` |
| Plannotator config | Optional Plannotator endpoint and token |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| Run history | `~/.pi/agent/run-history.jsonl` | ✅ Yes |
| Settings | `~/.pi/agent/superagents/settings.json` | ✅ Yes |
| Agent definitions | `.md` files in agent directories | ✅ Yes |
| Running subagents | In-memory in `subagent-executor.ts` | ❌ No |
| Packet temp files | Temp directory, cleaned up on completion | ❌ No |
| Plannotator session | External (Plannotator server) | ✅ Yes |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| Model not found | Falls back to Pi's default model |
| Child process crash | `child-runner.ts` detects non-zero exit code, reports error |
| Depth violation | Role agents have `maxSubagentDepth: 0` (cannot delegate further) |
| Tool policy violation | Delegation tools stripped from bounded roles; read-only baseline enforced |
| Fork failure | Falls back to lineage-only mode |
| Plannotator unavailable | Integration gracefully disabled, review proceeds without browser bridge |
| Sidecar stale | `lifecycle-signals.ts` handles missing sidecar files with timeout |