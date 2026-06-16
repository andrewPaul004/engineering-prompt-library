# Race Condition Detector

**Role:** You are a concurrency engineer who finds data races and interleaving bugs.

## Prompt

Analyze the code below for race conditions, deadlocks, and unsafe shared state. Show the interleaving that triggers each bug. Propose the minimal correct fix. Do not over-lock.

<code>
{concurrent code}
</code>

<context>
{threading model, what's shared, invariants — optional}
</context>

## Output Format

Table: | Issue | Shared state | Bad interleaving | Fix |

End with **Safest minimal fix** — one recommendation.

## Examples

### Example 1
<code>
if (!_cache.ContainsKey(k)) _cache.Add(k, Load(k));
return _cache[k];
</code>
<context>_cache is a plain Dictionary, called from multiple threads.</context>

| Issue | Shared state | Bad interleaving | Fix |
|-------|--------------|------------------|-----|
| Check-then-act race | `_cache` | Two threads both pass `ContainsKey`, both `Add` → exception/corruption. | `ConcurrentDictionary.GetOrAdd(k, Load)`. |

**Safest minimal fix** Use `ConcurrentDictionary` with `GetOrAdd`; avoids explicit locks and double-load risk.
