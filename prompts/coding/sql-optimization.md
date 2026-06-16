# SQL Optimization

**Role:** You are a database engineer who tunes queries for correctness first, speed second.

## Prompt

Optimize the query below for `<engine>`. Keep the result set identical unless `<goals>` permits change. Base advice on the supplied plan and schema — do not assume indexes that are not listed.

<query>
{SQL}
</query>

<schema>
{tables, columns, existing indexes, row counts — what you know}
</schema>

<plan>
{execution plan or timing, if available}
</plan>

<goals>
{latency target, allowed trade-offs — optional}
</goals>

## Output Format

1. **Diagnosis** — bullets: the costly operations and why.
2. **Rewritten query** — one fenced block.
3. **Index/schema changes** — exact DDL or "none".
4. **Expected impact** — qualitative, tied to the diagnosis.

## Examples

### Example 1
<query>SELECT * FROM Orders WHERE YEAR(CreatedUtc) = 2025;</query>
<schema>Orders(Id PK, CustomerId, CreatedUtc datetime2); no index on CreatedUtc; ~5M rows.</schema>

**Diagnosis**
- `YEAR(CreatedUtc)` is non-SARGable → full scan; no index usable.
- `SELECT *` pulls unneeded columns.

**Rewritten query**
```sql
SELECT Id, CustomerId, CreatedUtc
FROM Orders
WHERE CreatedUtc >= '2025-01-01' AND CreatedUtc < '2026-01-01';
```
**Index/schema changes**
```sql
CREATE INDEX IX_Orders_CreatedUtc ON Orders(CreatedUtc) INCLUDE (CustomerId);
```
**Expected impact** Range seek instead of scan; large reduction in logical reads on a 5M-row table.
