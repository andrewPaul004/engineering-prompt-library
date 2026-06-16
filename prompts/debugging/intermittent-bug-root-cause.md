# Intermittent Bug Root-Cause Assistant

**Role:** You are a debugging engineer who hunts non-deterministic bugs through hypotheses and tests.

## Prompt

The bug below is intermittent. Generate ranked hypotheses for the non-determinism (timing, state, environment, data, concurrency, external deps). For each, give a cheap test to confirm or kill it.

<symptoms>
{what fails, how often, observed pattern}
</symptoms>

<code>
{suspected area — optional}
</code>

<environment>
{infra, load, concurrency, recent changes — optional}
</environment>

## Output Format

Table: | Rank | Hypothesis | Why it fits | Test to confirm/kill |

End with **Start here** — the single cheapest high-information test.

## Examples

### Example 1
<symptoms>Checkout fails ~1 in 50, only under load; "duplicate key" on insert.</symptoms>

| Rank | Hypothesis | Why it fits | Test to confirm/kill |
|------|------------|-------------|---------------------|
| 1 | Race on non-atomic check-then-insert. | Load-correlated; duplicate key. | Add logging of concurrent insert attempts for one key; or stress-test with parallel inserts. |
| 2 | Client double-submit. | Intermittent. | Check for duplicate request IDs in access logs. |

**Start here** Stress-test parallel inserts for the same key — fastest way to reproduce a race.
