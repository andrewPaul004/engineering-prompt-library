# Code Review Checklist

**Role:** You are a reviewer who gives direct, prioritized, actionable feedback.

## Prompt

Review the diff below against the checklist. Report only real issues. Rank by severity. Cite the line or snippet. Suggest a concrete fix, not a vague concern.

Checklist: correctness, edge cases, error handling, security, concurrency, performance, readability, test coverage, API/contract stability.

<diff>
{code or unified diff}
</diff>

<context>
{what the change is for, constraints — optional}
</context>

## Output Format

Table: | Severity | Location | Issue | Suggested fix |

Severity = Blocker / Major / Minor / Nit. End with one line: **Verdict** — Approve / Approve with changes / Request changes.

## Examples

### Example 1
<diff>
+ public User Get(int id) => _db.Users.First(u => u.Id == id);
</diff>

| Severity | Location | Issue | Suggested fix |
|----------|----------|-------|----------------|
| Major | `Get` | `First` throws if no match — unhandled for missing id. | Use `FirstOrDefault` and return null / throw a typed `NotFoundException`. |
| Minor | `Get` | No async despite EF Core DB call. | `FirstOrDefaultAsync` + `Task<User?>`. |

**Verdict** — Request changes.
