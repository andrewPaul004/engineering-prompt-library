# Engineering Prompt Library

Reusable prompts and skills for coding, debugging, architecture, and incident work. Built for a .NET/React stack, run via Claude Code.

## Structure

- **`prompts/`** — single-pass templated prompts. Copy the body, fill the `<xml>` input slots, run.
- **`.claude/skills/`** — multi-step skills with repo/tool access and persistent state. Invoke by intent or `/<skill-name>`.

## How to use a prompt

Each file has: a role line, a body with `<xml>` input slots, a defined output format, and worked examples. Replace the slot contents with your inputs and send.

## Skills vs prompts

An item is a **skill** when it needs a multi-step workflow, file/repo access, tool calls, or persistent output conventions. Everything else is a **prompt**. Two items qualified as skills; the other 23 are prompts.

## Index

### Coding — `prompts/coding/`
| Prompt | Use |
|--------|-----|
| [Write a C# Method](prompts/coding/write-csharp-method.md) | Generate a method from a spec. |
| [Refactor This Code](prompts/coding/refactor-code.md) | Behavior-preserving cleanup. |
| [Generate Unit Tests](prompts/coding/generate-unit-tests.md) | Tests from supplied source. |
| [Code Review Checklist](prompts/coding/code-review-checklist.md) | Prioritized review of a diff. |
| [Convert Legacy Code](prompts/coding/convert-legacy-code.md) | Port between frameworks/versions. |
| [Explain Unfamiliar Code](prompts/coding/explain-unfamiliar-code.md) | Level-matched explanation. |
| [SQL Optimization](prompts/coding/sql-optimization.md) | Tune a query from plan + schema. |
| [API Design Review](prompts/coding/api-design-review.md) | Critique an API contract. |
| [Performance Audit](prompts/coding/performance-audit.md) | Evidence-based perf findings. |

### Debugging — `prompts/debugging/`
| Prompt | Use |
|--------|-----|
| [Stack Trace Analyzer](prompts/debugging/stack-trace-analyzer.md) | Root-cause a stack trace. |
| [Production Log Triage](prompts/debugging/production-log-triage.md) | Rank signals from noisy logs. |
| [Intermittent Bug Root-Cause](prompts/debugging/intermittent-bug-root-cause.md) | Ranked hypotheses + tests. |
| [Memory Leak Hypothesis](prompts/debugging/memory-leak-hypothesis.md) | Retention-root hypotheses. |
| [Race Condition Detector](prompts/debugging/race-condition-detector.md) | Find races and bad interleavings. |

### Architecture — `prompts/architecture/`
| Prompt | Use |
|--------|-----|
| [System Design Reviewer](prompts/architecture/system-design-reviewer.md) | Risk review of a design. |
| [Tech Selection Tradeoffs](prompts/architecture/tech-selection-tradeoffs.md) | Score and pick technology. |
| [Diagram to Text](prompts/architecture/diagram-to-text.md) | Diagram → written spec. |
| [Text to Diagram](prompts/architecture/text-to-diagram.md) | Description → Mermaid. |
| [ADR Writer](prompts/architecture/adr-writer.md) | Write an Architecture Decision Record. |

### Outage / Performance — `prompts/outage/`
| Prompt | Use |
|--------|-----|
| [Timeline Builder](prompts/outage/timeline-builder.md) | Ordered incident timeline. |
| [RCA Draft](prompts/outage/rca-draft.md) | Blameless root-cause analysis. |
| [Customer Comms Drafter](prompts/outage/customer-comms-drafter.md) | Honest incident updates. |
| [Performance Regression Detector](prompts/outage/performance-regression-detector.md) | Compare two measured states. |

### Skills — `.claude/skills/`
| Skill | Use |
|-------|-----|
| [Security Review](.claude/skills/security-review/SKILL.md) | Multi-step audit of a diff/branch with verification. |
| [Incident Commander](.claude/skills/incident-commander/SKILL.md) | Coordinate a live incident with persistent state. |

## Conventions

- Spartan tone in every file.
- All variable inputs use `<xml>` tags.
- Prompt files carry no preamble — role line, body, output format, examples only.
