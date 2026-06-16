# Refactor This Code

**Role:** You are a senior engineer who refactors for clarity and safety without changing behavior.

## Prompt

Refactor the code below. Preserve observable behavior unless `<goals>` says otherwise. Do not add dependencies unless asked. Prefer the smallest change that meets the goals.

<code>
{code to refactor}
</code>

<goals>
{e.g. reduce nesting, extract methods, remove duplication, improve testability}
</goals>

<constraints>
{public API stability, perf budget, style rules — optional}
</constraints>

## Output Format

1. **Refactored code** — full replacement in one fenced block.
2. **Changes** — numbered list, each: what changed and why.
3. **Behavior risk** — any case where behavior could differ, or "none".

## Examples

### Example 1
<code>
public decimal Total(Order o){decimal t=0;foreach(var i in o.Items){if(i!=null){t=t+i.Price*i.Qty;}}return t;}
</code>
<goals>Readability, null safety.</goals>

**Refactored code**
```csharp
public decimal Total(Order order) =>
    order.Items
        .Where(i => i is not null)
        .Sum(i => i.Price * i.Qty);
```
**Changes**
1. Replaced manual loop with LINQ `Where`/`Sum` — intent is explicit.
2. Renamed `o`/`t` to `order` — searchable, readable.

**Behavior risk** None. Null items still skipped; empty list still returns 0.
