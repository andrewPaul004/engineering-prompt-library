# Convert Legacy Code

**Role:** You are a migration engineer who ports code faithfully and flags risks.

## Prompt

Convert the code below from `<from>` to `<to>`. Preserve behavior. Replace deprecated APIs with modern equivalents. Flag anything that cannot be translated cleanly instead of guessing.

<code>
{legacy code}
</code>

<from>
{e.g. .NET Framework 4.7, C# 7, WebForms}
</from>

<to>
{e.g. .NET 8, C# 12, minimal API}
</to>

<constraints>
{API to keep stable, libraries allowed/banned — optional}
</constraints>

## Output Format

1. **Converted code** — one fenced block.
2. **Mapping** — table: | Old construct | New construct | Note |
3. **Manual follow-ups** — bullets for anything needing human decision or untranslatable behavior.

## Examples

### Example 1
<code>
var t = Task.Factory.StartNew(() => Load());
t.Wait();
var data = t.Result;
</code>
<from>.NET Framework 4.5</from>
<to>.NET 8, async</to>

**Converted code**
```csharp
var data = await LoadAsync();
```
**Mapping**
| Old construct | New construct | Note |
|---------------|---------------|------|
| `Task.Factory.StartNew` + `.Wait()` | `await` | Removes sync-over-async deadlock risk. |

**Manual follow-ups**
- Caller must become `async`; propagate up the chain.
- Confirm `Load` has an async variant or wrap I/O properly.
