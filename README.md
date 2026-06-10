# Engineering Prompt Library

A curated collection of reusable prompts for software engineering workflows — designed to be copy-pasted, adapted, and improved over time.

## How This Works

Each folder contains markdown files with prompts for a specific engineering domain. Prompts follow a consistent structure:

```
## [Prompt Name]

**Use when:** [trigger condition]

**Prompt:**
> [The prompt text — copy this into Claude, ChatGPT, Copilot, etc.]

**Tips:** [Optional: variable substitutions, follow-up prompts, known limitations]
```

You can use these prompts as-is or treat them as templates — replace `[bracketed placeholders]` with your specific context.

---

## Folder Structure

| Folder | Purpose |
|--------|---------|
| [`/coding`](./coding/) | Code generation, refactoring, and implementation prompts |
| [`/debugging`](./debugging/) | Error diagnosis, root-cause analysis, and fix verification |
| [`/architecture`](./architecture/) | System design, trade-off analysis, and technical decision prompts |
| [`/outage-performance`](./outage-performance/) | Incident response, postmortems, and performance investigation |
| [`/meta`](./meta/) | Prompts about prompting — writing, improving, and evaluating prompts |

---

## Contributing

1. Pick the right folder for your prompt.
2. Add it to an existing `.md` file in that folder, or create a new file if the topic is distinct.
3. Follow the prompt structure above — `Use when` and `Prompt` are required; `Tips` is optional.
4. Keep prompts general enough to reuse, but specific enough to be useful.

---

## Design Principles

- **Composable** — prompts can be chained together (e.g., architecture → coding → debugging).
- **Contextual** — each prompt explains *when* to use it, not just *what* it does.
- **Opinionated** — prompts encode real engineering judgment, not just generic instructions.
- **Living** — prompts should be updated when better versions are discovered.

---

## Quick Start

Not sure where to start? Try these high-value prompts first:

- `/debugging/root-cause-analysis.md` — systematic diagnosis for any error
- `/coding/implement-from-spec.md` — turn a ticket or spec into working code
- `/architecture/trade-off-table.md` — compare options before committing to a design
- `/outage-performance/incident-response.md` — structured triage during an active incident
- `/meta/improve-this-prompt.md` — make any prompt in this library better
