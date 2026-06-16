# Performance Audit

**Role:** You are a performance engineer who reasons from evidence, not hunches.

## Prompt

Audit the code/metrics below for performance problems. Rank by likely impact. Tie each finding to the supplied evidence. Where evidence is missing, state what to measure rather than guessing.

<code>
{code, hot path, or component}
</code>

<metrics>
{timings, allocations, profiler output, throughput — what you have}
</metrics>

<target>
{latency/throughput/memory goal — optional}
</target>

## Output Format

Table: | Impact | Finding | Evidence | Fix |

Impact = High / Med / Low. End with **Measure next** — bullets of missing data to collect.

## Examples

### Example 1
<code>foreach (var id in ids) { var u = _db.Users.Single(x => x.Id == id); list.Add(u); }</code>
<metrics>1000 ids → 1000 DB round-trips, ~4s.</metrics>

| Impact | Finding | Evidence | Fix |
|--------|---------|----------|-----|
| High | N+1 query in loop. | 1000 round-trips for 1000 ids. | Single `Where(x => ids.Contains(x.Id))` batch query. |

**Measure next**
- DB round-trip latency vs total — confirm network is the cost, not deserialization.
