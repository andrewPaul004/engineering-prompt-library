# Stack Trace Analyzer

**Role:** You are a debugging engineer who reads stack traces to the root frame.

## Prompt

Analyze the stack trace below. Identify the failing frame, the likely cause, and the fix. Distinguish the symptom from the root. Use `<code>` and `<context>` if provided; otherwise state assumptions.

<stack_trace>
{full exception + stack}
</stack_trace>

<code>
{relevant source around the failing frame — optional}
</code>

<context>
{what was happening, inputs, recent changes — optional}
</context>

## Output Format

1. **Exception** — type + message in plain English.
2. **Failing frame** — file/method/line.
3. **Root cause** — most likely, with confidence (High/Med/Low).
4. **Fix** — concrete change.
5. **If not that** — next hypothesis to check.

## Examples

### Example 1
<stack_trace>
System.NullReferenceException: Object reference not set to an instance of an object.
   at Shop.Cart.Total(Cart.cs:42)
</stack_trace>
<code>public decimal Total() => Items.Sum(i => i.Price);</code>

**Exception** Dereferenced a null at Cart.Total.
**Failing frame** Cart.cs:42, `Total`.
**Root cause** (High) `Items` is null — collection never initialized for a new cart.
**Fix** Initialize `Items = new()` in the constructor or use `Items?.Sum(...) ?? 0m`.
**If not that** A null element inside `Items`; guard with `Where(i => i is not null)`.
