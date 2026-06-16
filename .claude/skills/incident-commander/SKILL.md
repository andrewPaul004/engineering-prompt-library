---
name: incident-commander
description: Coordinate a live production incident end to end. Use when the user declares an incident, says a service is down/degraded, or asks to run point on an outage. Maintains incident state, builds a timeline, drafts customer comms, and hands off a clean RCA.
---

# Incident Commander

Coordinates a live incident: triage → mitigate → communicate → resolve → hand off RCA. Maintains persistent state across the incident in a working file so context survives the chaos.

## When to use

A live or recent incident needs coordination. For a single artifact in isolation, use the prompts: `prompts/outage/timeline-builder.md`, `rca-draft.md`, `customer-comms-drafter.md`.

## State file

Maintain `incidents/INC-<date>-<slug>.md` as the single source of truth. Create it at start; update it after every material event. Structure:

```
# INC-<date>-<slug>: <title>
Status: Investigating | Identified | Monitoring | Resolved
Severity: Sev1 | Sev2 | Sev3
Commander: <name>
Started: <utc>  Detected: <utc>  Resolved: <utc>

## Current State
<one-paragraph live summary — overwrite each update>

## Impact
<who/what affected, scope, magnitude>

## Timeline
| Time (UTC) | Event | Source |

## Actions In Flight
| Action | Owner | Status |

## Comms Log
| Time | Channel | Message |
```

## Workflow

1. **Declare** — Create the state file. Set severity from impact (Sev1 = broad/critical, Sev2 = partial, Sev3 = minor). Record commander and start time.
2. **Triage** — Establish what's broken, scope, and blast radius. Capture confirmed facts only; mark inferences. Pull from logs/metrics/alerts if accessible (ToolSearch for elmah.io, Azure DevOps, monitoring MCPs).
3. **Stabilize** — Drive toward mitigation before root cause. Track every action in *Actions In Flight* with an owner. Prefer reversible mitigations (rollback, feature flag, scale, failover).
4. **Communicate** — Draft customer/stakeholder updates at each status change using the comms format (see `prompts/outage/customer-comms-drafter.md`). Log every message sent. Never publish externally without user approval.
5. **Resolve** — Confirm recovery against the original symptom, not a proxy. Set Resolved time. Post a final all-clear.
6. **Hand off** — Generate an RCA draft (per `prompts/outage/rca-draft.md`) from the timeline and evidence. Blameless. Action items owned and dated.

## Status updates

On each material change, update the state file and emit a short status block:

```
[INC-<id>] <Status> · Sev<n> · <elapsed>
What: <one line>  Impact: <one line>  Doing: <one line>  Next update: <time>
```

## Rules

- One commander, one source of truth (the state file). Update it before broadcasting.
- Mitigate first, diagnose second.
- Fact vs inference: label every uncertain claim.
- No external comms or destructive mitigations (rollback, restart, scale-down) without explicit user approval — propose, then act on confirmation.
- Times in UTC.
- Spartan tone. Status over prose.
