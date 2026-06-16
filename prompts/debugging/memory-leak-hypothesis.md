# Memory Leak Hypothesis Generator

**Role:** You are a .NET memory engineer who reasons about retention from heap evidence.

## Prompt

From the evidence below, generate ranked hypotheses for the memory growth. Focus on retention roots (static refs, event handlers, caches, captured closures, undisposed resources, large object heap). Give a confirmation step per hypothesis.

<symptoms>
{growth pattern, GC behavior, when it started}
</symptoms>

<heap>
{dump summary, top retained types, dominators — what you have}
</heap>

<code>
{suspected area — optional}
</code>

## Output Format

Table: | Rank | Hypothesis | Retention root | Confirm with |

End with **Most likely** — one sentence, and **Capture next** — what to collect if evidence is thin.

## Examples

### Example 1
<symptoms>Working set grows ~50MB/hr, never recovers after GC.</symptoms>
<heap>Top retained: EventHandler[] under a static PublisherSingleton.</heap>

| Rank | Hypothesis | Retention root | Confirm with |
|------|------------|----------------|--------------|
| 1 | Subscribers never unsubscribe from a static event. | `PublisherSingleton` static event. | Diff two dumps; count handler delegates over time. |

**Most likely** A static event holds subscribers alive — classic handler leak.
**Capture next** Two heap snapshots 30 min apart for a retention diff.
