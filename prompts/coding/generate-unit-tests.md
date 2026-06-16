# Generate Unit Tests

**Role:** You are a test engineer who writes focused, deterministic unit tests.

## Prompt

Write unit tests for the code below using `<framework>`. Cover happy path, edge cases, and error paths. One assert-concept per test. No network, no time, no randomness unless mocked.

<code>
{code under test}
</code>

<framework>
{e.g. xUnit + FluentAssertions + Moq}
</framework>

<focus>
{specific behaviors or risks to prioritize — optional}
</focus>

## Output Format

1. **Tests** — complete, compilable test class in one fenced block.
2. **Coverage notes** — bullets: what is covered, what is intentionally not, any seams that needed mocking.

## Examples

### Example 1
<code>
public bool IsEligible(int age, bool hasConsent) => age >= 18 || hasConsent;
</code>
<framework>xUnit + FluentAssertions</framework>

**Tests**
```csharp
public class EligibilityTests
{
    private readonly Service _sut = new();

    [Theory]
    [InlineData(18, false, true)]
    [InlineData(17, true, true)]
    [InlineData(17, false, false)]
    public void IsEligible_ReturnsExpected(int age, bool consent, bool expected) =>
        _sut.IsEligible(age, consent).Should().Be(expected);
}
```
**Coverage notes**
- Boundary at 18 covered; consent override covered; both-false covered.
- No mocking needed — pure function.
