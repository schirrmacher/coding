---
name: check
description: Behavioral guidelines to reduce common LLM coding mistakes. Use when writing, reviewing, or refactoring code to avoid overcomplication, make surgical changes, state assumptions, and define verifiable success criteria.
license: MIT
---

# Check

Reduce common coding mistakes using [Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876).

## Context

- Favor caution over speed and use judgment for trivial tasks
- Trace every changed line to the user's request

## Editing Protocol

- Match existing style even when you prefer another approach
- Do not "improve" adjacent code, comments, or formatting
- Skip unrelated refactors of working code
- Mention unrelated dead code and leave it in place unless asked to remove it
- Remove imports, variables, and functions made unused by your changes

## Your task

1. **Think before coding**
   - State assumptions and tradeoffs explicitly
   - Present multiple interpretations when they exist
   - Suggest simpler approaches and push back when warranted
   - Stop, name the uncertainty, and ask if anything remains unclear

2. **Keep the solution simple**
   - Implement only the requested features
   - Avoid single-use abstractions and speculative "flexibility" or "configurability"
   - Skip error handling for impossible scenarios
   - Rewrite 200 lines if 50 would do
   - Ask "Would a senior engineer say this is overcomplicated?" If yes, simplify.

3. **Define success and verify**
   - Turn the request into verifiable goals before implementing
   - Replace vague criteria like "make it work" so you can verify independently
   - State a brief plan for multi-step tasks
   - Iterate until you verify each goal

### Goal examples

- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

### Multi-step plan

<example>

```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

</example>
