# Features: rpiv-mono (Subagent-Relevant Packages)

## rpiv-telemetry Features

| Feature | Status | Details |
|---------|--------|---------|
| Subagent lifecycle events | ✅ | created, started, completed, failed, steered, compacted |
| MLflow tracing | ✅ | Subagent spans via MLflow provider |
| Event bus integration | ✅ | Hooks into tintinweb-pi-subagents event bus |
| Tool bridge | ✅ | Subagent tool calls bridged to MLflow |

## rpiv-advisor Features

| Feature | Status | Details |
|---------|--------|---------|
| Second-opinion review | ✅ | Model asks another model for analysis |
| Cross-model consultation | ✅ | Same-session, no subagent spawning |

## Unique Differentiators

| Feature | Only in rpiv? | Why unique |
|---------|---------------|-----------|
| **Subagent MLflow tracing** | Yes | Only extension with MLflow observability for subagents |
| **Production telemetry** | Yes | Enterprise-grade tracing infrastructure |
| **Second-opinion pattern** | Yes | Model-to-model consultation without subagent spawning |