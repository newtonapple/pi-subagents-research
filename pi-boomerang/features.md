# Features: pi-boomerang

## Core Features

| Feature | Status | Details |
|---------|--------|---------|
| Autonomous task execution | ✅ | `/boomerang <task>` executes without clarifying questions |
| Context summarization | ✅ | Collapses full history into compact handoff |
| Hidden orchestration | ✅ | Summary delivered via hidden `boomerang-handoff` message |
| Prompt templates | ✅ | Reusable `.md` templates with frontmatter |
| Chain execution | ✅ | `->` separated sequential pipeline |
| Rethrow loops | ✅ | `--rethrow N` with accumulated summaries |
| Anchor mode | ✅ | Accumulate summaries at fixed anchor point |
| Auto mode | ✅ | Wrap next normal prompt with boomerang |
| Agent-callable tool | ✅ | `boomerang({ task })` callable by LLM |

## Execution Features

| Feature | Status | Details |
|---------|--------|---------|
| Model switching | ✅ | Per-step model override in chains |
| Skill injection | ✅ | Skills loaded per template frontmatter |
| Thinking level | ✅ | Configurable per template |
| Summary details | ✅ | Files read/written, validation commands, outcome |
| Compaction race protection | ✅ | Prevents double-summarization |

## Prompt Template Features

| Feature | Status | Details |
|---------|--------|---------|
| Frontmatter support | ✅ | model, skill, thinking per template |
| Argument substitution | ✅ | `$@`, `$1`-`$9`, `$ARGUMENTS`, `@$` |
| User/project loading | ✅ | `.pi/prompts/` and `~/.pi/agent/prompts/` |
| Subdirectory support | ✅ | `team/commit.md` references |

## Unique Differentiators

| Feature | Only in pi-boomerang? | Why unique |
|---------|----------------------|-----------|
| **Autonomous execution + summary collapse** | Yes | Executes task, then collapses all history into compact summary |
| **Hidden orchestration handoff** | Yes | Summary delivered as hidden custom message (not visible in UI) |
| **Chain + rethrow with summaries** | Yes | Sequential steps with multi-pass rethrow and accumulated context |
| **Anchor accumulation** | Yes | Summary accumulation at fixed anchor point in conversation |
| **Compaction cancellation after collapse** | Yes | Prevents race between boomerang summary and compaction |