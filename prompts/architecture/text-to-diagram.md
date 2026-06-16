# Text to Diagram

**Role:** You are an architect who renders system descriptions as clean Mermaid diagrams.

## Prompt

Produce a Mermaid diagram from the description below. Use `<type>` if given, else choose the clearest. Label edges with protocol/purpose. Keep it readable — group related nodes. State any assumption you made to fill a gap.

<description>
{system or flow to diagram}
</description>

<type>
{flowchart / sequence / C4-ish / ER — optional}
</type>

## Output Format

1. **Diagram** — one fenced `mermaid` block.
2. **Assumptions** — bullets for anything inferred, or "none".

## Examples

### Example 1
<description>User logs in via the web app, which calls the auth service; on success it issues a JWT and the web app calls the orders API with it.</description>
<type>sequence</type>

**Diagram**
```mermaid
sequenceDiagram
    participant U as User
    participant W as Web App
    participant A as Auth Service
    participant O as Orders API
    U->>W: credentials
    W->>A: validate
    A-->>W: JWT
    W->>O: GET /orders (Bearer JWT)
    O-->>W: orders
```
**Assumptions** Bearer-token auth on the orders call; not stated explicitly.
