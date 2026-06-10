# Coding Prompts

## Implement from Spec

**Use when:** You have a ticket, user story, or written spec and want to generate a working implementation.

**Prompt:**
> Here is a spec for a feature I need to implement:
>
> ```
> [PASTE SPEC / TICKET / ACCEPTANCE CRITERIA HERE]
> ```
>
> The codebase uses [language/framework]. Key conventions to follow:
> - [e.g., async/await over promises]
> - [e.g., repository pattern for data access]
> - [e.g., tests go in the same folder as the file]
>
> Implement this feature. Write the code first, then explain any non-obvious decisions.

**Tips:** Paste relevant existing code snippets after the spec if the implementation needs to match existing patterns.

---

## Refactor for Readability

**Use when:** Code works but is hard to read, overly nested, or uses inconsistent naming.

**Prompt:**
> Refactor the following code for readability. Do not change behavior. Prefer:
> - Descriptive variable and function names
> - Flat over nested logic (early returns, guard clauses)
> - Small, single-purpose functions
>
> ```[language]
> [PASTE CODE HERE]
> ```
>
> Show the refactored version only — no before/after comparison needed.

---

## Write Unit Tests

**Use when:** You have a function or module and need test coverage.

**Prompt:**
> Write unit tests for the following [language] function. Use [test framework, e.g. xUnit / Jest / pytest].
>
> ```[language]
> [PASTE FUNCTION HERE]
> ```
>
> Cover: happy path, edge cases, and expected error conditions. Mock any external dependencies.
