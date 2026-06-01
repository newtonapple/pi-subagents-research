# Architecture: rpiv-mono

**Package:** `rpiv-mono` | **Author:** juicesharp | **Type:** Monorepo (telemetry, advisor, workflow, voice, web)

## Communication Channels

### rpiv-telemetry
| Channel | Details |
|---------|---------|
| **Event bus** | Instrumentation hooks into `tintinweb-pi-subagents` event bus via `subagent-handlers.ts` |
| **MLflow bridge** | `providers/mlflow/pi-subagents-tool-bridge.ts` bridges subagent events to MLflow |
| **Lifecycle events** | Created, started, completed, failed, steered, compacted |

### rpiv-advisor
| Channel | Details |
|---------|---------|
| **Same-session consultation** | Model asks another model for review within the same session |

## Logging

| Package | Details |
|---------|---------|
| **rpiv-telemetry** | Subagent tracing spans via `providers/mlflow/subagent-spans.ts` — hierarchical timing spans with MLflow backend |
| **rpiv-advisor** | No dedicated logging — outputs review results as tool response |

## UI / Rendering

| Package | Details |
|---------|---------|
| **rpiv-telemetry** | No custom UI — observability data sent to MLflow backend |
| **rpiv-advisor** | No custom UI — review results returned as standard tool output |

## Subagent / Child Process Model

### rpiv-telemetry
- **No subagent spawning** — This is an observability/monitoring layer
- **Instruments subagent lifecycle events** — Reacts to events emitted by tintinweb-pi-subagents
- **Subagent spans** — Creates MLflow tracing spans for subagent execution

### rpiv-advisor
- **No subagent spawning** — This is a second-opinion pattern (in-process consultation)
- **No child processes** — Review performed within the same session

### Artifacts
- **rpiv-telemetry**: MLflow trace data (external to Pi)
- **rpiv-advisor**: Review result inline in tool response

## Configuration

| Package | Path | Details |
|---------|------|---------|
| rpiv-telemetry | `settings.json` | MLflow endpoint, tracing config |
| rpiv-advisor | `settings.json` | Review model, review depth |

## State Persistence

| Data | Storage | Survives Restart? |
|------|---------|-------------------|
| rpiv-telemetry traces | MLflow backend (external) | ✅ Yes |
| rpiv-advisor | No persistent state | N/A |

## Error Handling

| Failure Mode | Mechanism |
|-------------|-----------|
| MLflow unreachable | Tracing silently disabled, error logged |
| Review model unavailable | Falls back to default model |