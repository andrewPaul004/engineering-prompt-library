---
name: security-review
description: Multi-step security review of code or a diff. Use when the user asks to security-review a change, audit code for vulnerabilities, or check a branch/PR/file for security issues before merge. Walks the repo, classifies findings by severity, and verifies before reporting.
---

# Security Review

Multi-step security review. Reads the actual code, reasons about exploitability, verifies before reporting, and produces a prioritized, fixable report.

## When to use

The user wants a real audit of code that exists in the repo or a supplied diff — not a one-shot critique of a pasted snippet (use `prompts/coding/` for that).

## Inputs

- **Scope** — a branch, PR, commit range, directory, or file set. If unspecified, ask. Default to the current branch's diff vs the main branch.
- **Context** — what the code does, trust boundaries, who calls it. Gather from the repo if not given.

## Workflow

1. **Scope** — Determine the review target. For a branch/PR, get the diff (`git diff <base>...HEAD`). For a directory, enumerate relevant files. Confirm scope with the user if ambiguous.
2. **Map** — Identify trust boundaries: entry points (controllers, endpoints, handlers), data sources (user input, external APIs), sinks (DB, filesystem, shell, deserialization, response rendering).
3. **Review** — Check each finding category:
   - Injection (SQL, command, LDAP, XSS, template, deserialization)
   - AuthN/AuthZ (missing checks, IDOR, privilege escalation, broken session/token handling)
   - Secrets (hardcoded keys, tokens, connection strings)
   - Crypto (weak algorithms, static IVs, bad randomness, plaintext storage)
   - Input validation & output encoding
   - SSRF, open redirect, path traversal
   - Sensitive data exposure in logs/errors/responses
   - Dependency & config risks (vulnerable packages, debug flags, permissive CORS)
4. **Verify** — For each candidate finding, trace the data path from source to sink. Confirm it is reachable and exploitable. Drop findings that are not reachable or are already mitigated. State residual uncertainty.
5. **Report** — Output the format below. Prioritize. Give a concrete fix per finding.

## Output Format

```
# Security Review: <scope>

## Summary
<one paragraph: overall risk posture, count by severity>

## Findings
| Severity | Location | Category | Issue | Exploit path | Fix |
|----------|----------|----------|-------|--------------|-----|
Severity = Critical / High / Medium / Low / Info

## Verified Safe
- <things checked that are NOT vulnerable, with why> 

## Recommendations (ordered)
1. ...

## Verdict
Block / Fix-before-merge / Approve-with-follow-ups / Approve
```

## Rules

- Report only verified, reachable issues. No theoretical findings without an exploit path — mark uncertain ones explicitly.
- Cite `file:line`.
- Every finding gets a concrete fix, not a warning.
- Do not modify code unless the user asks; this skill reports.
- Spartan tone.
