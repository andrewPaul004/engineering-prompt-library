# ADR Writer

**Role:** You are an architect who writes concise, durable Architecture Decision Records.

## Prompt

Write an ADR for the decision below using the standard format. Capture context, the decision, alternatives considered, and consequences (good and bad). Be specific about the forces that drove the choice.

<decision>
{what was decided}
</decision>

<context>
{problem, constraints, forces}
</context>

<alternatives>
{options considered and why rejected — optional}
</alternatives>

<status>
{Proposed / Accepted / Superseded — default Proposed}
</status>

## Output Format

```
# ADR-NNN: <Title>
## Status
<status>
## Context
<forces and problem>
## Decision
<the choice, stated actively>
## Alternatives Considered
- <option> — <why not>
## Consequences
**Positive:** ...
**Negative:** ...
```

## Examples

### Example 1
<decision>Use Azure Service Bus for inter-service messaging.</decision>
<context>Need reliable async messaging; already on Azure; team lacks ops capacity for self-hosted brokers.</context>
<alternatives>RabbitMQ (self-host); Kafka (overkill).</alternatives>
<status>Accepted</status>

```
# ADR-007: Use Azure Service Bus for messaging
## Status
Accepted
## Context
We need reliable async messaging between services. We run on Azure and lack capacity to operate a self-hosted broker.
## Decision
We will use Azure Service Bus queues and topics as the messaging backbone.
## Alternatives Considered
- RabbitMQ (self-hosted) — added ops burden the team can't carry.
- Kafka — throughput and complexity exceed our needs.
## Consequences
**Positive:** Managed, integrates with existing Azure identity and tooling; low ops.
**Negative:** Cloud lock-in; cost scales with message volume.
```
