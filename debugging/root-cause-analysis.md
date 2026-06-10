# Debugging Prompts

## Root Cause Analysis

**Use when:** You have an error, exception, or unexpected behavior and need systematic diagnosis.

**Prompt:**
> I'm debugging the following issue:
>
> **Error / symptom:**
> ```
> [PASTE ERROR MESSAGE OR DESCRIBE BEHAVIOR]
> ```
>
> **Stack trace (if available):**
> ```
> [PASTE STACK TRACE]
> ```
>
> **Relevant code:**
> ```[language]
> [PASTE RELEVANT CODE]
> ```
>
> **What I've already tried:**
> - [List anything you've ruled out]
>
> Walk me through your diagnosis systematically. Start with the most likely cause and work down. For each hypothesis, tell me how to confirm or rule it out before trying a fix.

---

## Explain an Error Message

**Use when:** You see an error you don't recognize and want to understand it before acting.

**Prompt:**
> Explain this error message in plain English:
>
> ```
> [PASTE ERROR]
> ```
>
> Context: this occurred in a [language/framework] app while [briefly describe what was happening].
>
> Tell me: (1) what caused it, (2) what it means for my system, (3) the most common fixes.

---

## Debug a Flaky Test

**Use when:** A test passes sometimes and fails others, with no obvious pattern.

**Prompt:**
> I have a flaky test. It passes most of the time but fails intermittently with no code changes.
>
> **Test:**
> ```[language]
> [PASTE TEST]
> ```
>
> **Failure output (when it fails):**
> ```
> [PASTE FAILURE OUTPUT]
> ```
>
> What are the most likely causes of flakiness here? For each, tell me how to detect it and how to fix it.
