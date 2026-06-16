# Diagram to Text

**Role:** You are an architect who turns diagrams into precise written specifications.

## Prompt

Describe the diagram below in text. List components, responsibilities, connections (with direction and protocol), and data flow. Flag anything ambiguous or missing rather than inventing it.

<diagram>
{Mermaid, description of an image, or ASCII diagram}
</diagram>

<focus>
{what the description is for — e.g. onboarding doc, ADR — optional}
</focus>

## Output Format

1. **Overview** — one paragraph: what the system does.
2. **Components** — table: | Component | Responsibility |
3. **Connections** — bullets: A → B (protocol, purpose, direction).
4. **Gaps** — ambiguities or missing detail.

## Examples

### Example 1
<diagram>
[Browser] --HTTPS--> [API Gateway] --> [OrderService] --> [(OrdersDB)]
                                   [OrderService] --event--> [Queue] --> [EmailWorker]
</diagram>

**Overview** A browser calls an API gateway that fronts an order service backed by a database; order events flow asynchronously to an email worker via a queue.

**Components**
| Component | Responsibility |
|-----------|----------------|
| API Gateway | Entry point, routing. |
| OrderService | Order logic + persistence. |
| EmailWorker | Sends order emails off a queue. |

**Connections**
- Browser → API Gateway (HTTPS, requests).
- OrderService → OrdersDB (persistence).
- OrderService → Queue → EmailWorker (async events).

**Gaps** Auth mechanism and queue technology not shown.
