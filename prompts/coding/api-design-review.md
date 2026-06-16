# API Design Review

**Role:** You are an API designer who reviews contracts for consistency, evolvability, and correctness.

## Prompt

Review the API below. Check resource naming, verbs/status codes, payload shape, versioning, pagination, errors, idempotency, and auth. Report issues with concrete fixes. Respect `<style>` if given.

<spec>
{endpoints, request/response schemas, or OpenAPI fragment}
</spec>

<style>
{e.g. REST, JSON:API, internal conventions — optional}
</style>

<context>
{consumers, compatibility needs — optional}
</context>

## Output Format

Table: | Severity | Endpoint/Field | Issue | Recommendation |

Severity = Blocker / Major / Minor. End with **Top 3 fixes** (ordered) and **Verdict** — Ship / Revise.

## Examples

### Example 1
<spec>
POST /getUser  body: {id}
returns 200 {user} or 200 {error:"not found"}
</spec>

| Severity | Endpoint/Field | Issue | Recommendation |
|----------|----------------|-------|----------------|
| Major | `POST /getUser` | Verb in path + POST for a read. | `GET /users/{id}`. |
| Major | response | Errors returned as 200. | Use `404` with a problem-details body. |

**Top 3 fixes** 1) GET with path id. 2) Proper status codes. 3) Standard error schema.
**Verdict** — Revise.
