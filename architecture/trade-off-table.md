# Architecture Prompts

## Trade-off Table

**Use when:** You're deciding between two or more approaches and need a structured comparison before committing.

**Prompt:**
> I need to choose between the following approaches for [describe the problem]:
>
> - Option A: [brief description]
> - Option B: [brief description]
> - Option C (if applicable): [brief description]
>
> Context: [team size, scale, tech stack, timeline, key constraints]
>
> Build a trade-off table comparing these on: complexity, scalability, maintainability, time to implement, and operational burden. Then give me your recommendation and the one scenario where you'd change your answer.

---

## Design a System from Requirements

**Use when:** You have a set of requirements and need a high-level design before writing any code.

**Prompt:**
> Design a system that satisfies these requirements:
>
> **Functional requirements:**
> - [list them]
>
> **Non-functional requirements:**
> - [e.g., 99.9% uptime, sub-200ms p95 latency, 10k concurrent users]
>
> Produce: (1) component diagram in text/ASCII, (2) key data flows, (3) where the hardest scaling problems will appear, (4) what you'd defer to v2.

---

## Review an Architecture Decision Record (ADR)

**Use when:** You've written an ADR and want a second opinion before publishing it.

**Prompt:**
> Review this Architecture Decision Record and give me feedback:
>
> ```
> [PASTE ADR]
> ```
>
> Evaluate: (1) is the problem statement clear? (2) are the alternatives genuinely considered? (3) are the consequences honest about downsides? (4) is anything missing that would make this decision hard to revisit later?
