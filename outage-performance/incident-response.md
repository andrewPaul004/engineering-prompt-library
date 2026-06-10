# Outage & Performance Prompts

## Incident Response Triage

**Use when:** Something is broken in production and you need structured triage fast.

**Prompt:**
> We have an active incident. Help me triage it systematically.
>
> **Symptom:** [what users are experiencing]
> **First detected:** [time]
> **Scope:** [% of users affected, which regions/services]
> **Recent changes:** [deploys, config changes, infrastructure changes in last 24h]
> **Error signals:** [paste any relevant logs, metrics, or alerts]
>
> Give me: (1) the top 3 hypotheses ranked by likelihood, (2) the fastest way to confirm or rule out each one, (3) immediate mitigation options while the root cause is investigated.

---

## Write a Postmortem

**Use when:** An incident is resolved and you need to write a blameless postmortem.

**Prompt:**
> Help me write a blameless postmortem for this incident:
>
> **What happened:** [timeline of events]
> **Impact:** [duration, users affected, revenue/SLA impact if known]
> **Root cause:** [what we found]
> **How we fixed it:** [immediate fix + any permanent fix]
>
> Structure it with: Summary, Timeline, Root Cause, Contributing Factors, Impact, What Went Well, What Went Poorly, Action Items (with owners and deadlines).

---

## Diagnose a Performance Regression

**Use when:** Something is measurably slower than before and you need to find why.

**Prompt:**
> I have a performance regression I need to diagnose.
>
> **What's slow:** [endpoint, job, query, etc.]
> **Before:** [baseline metric — e.g., p95 = 120ms]
> **After:** [current metric — e.g., p95 = 890ms]
> **When it started:** [approximate date or deploy]
> **Available data:** [what metrics/traces/profiles I have]
>
> What are the most likely causes? Walk me through a structured investigation — what to look at first, what each data point would tell me, and how to narrow it down.
