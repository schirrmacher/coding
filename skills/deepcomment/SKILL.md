---
name: deepcomment
description: Audit comments with no comments as the default. Delete noise, retain only useful non-obvious information or required content, and match surviving comments to surrounding style. Edits in place; defaults to the current unstaged changes.
triggers:
  - phrase: "/deepcomment"
  - phrase: "review the comments"
  - phrase: "audit the comments"
  - phrase: "challenge the comments"
  - phrase: "clean up the comments"
  - phrase: "are these comments useful"
---

# Deep Comment

Keep comments only when removing them would lose useful, non-obvious information.

## Context

Use the first applicable target.

1. Edit a named file, class, or function in place
2. For pasted or quoted code, return only the cleaned code in chat
3. Otherwise edit comments in current unstaged changes (`git diff`)

## Comment Protocol

- Make every deletion reviewable via `git diff`
- For wholly untracked files without a baseline, check overwrite authorization
- Unless already authorized, show the result and confirm before overwriting
- Report issues outside the target with locations and leave them untouched
- Suggest code changes separately to keep the audit focused on comments

### Usefulness

Ask **What useful information would the reader lose without this?**

- Delete comments with no concrete answer, even if none remain
- Remove restatements, obvious explanations, dividers, and dead commented code
- Remove obsolete notes and commentary on the conversation or current edit
- Test reasons, warnings, contracts, and references for necessary information
- Judge API documentation from the caller's perspective

### Accuracy

- Preserve required wording and syntax in docs, legal notices, and directives
- Keep constraints, decisions, obligations, and sources readers cannot infer
- Verify rationales against code, existing docs, or supplied context
- Never invent a “why” to save a redundant “what,” because it misleads readers
- Keep useful qualifications and references regardless of comment length

## Your task

1. **Inspect the context**
   - Read the enclosing function, class, or section and comparable nearby code
   - Include inline and block comments, docstrings, doc-comments, and headers
   - Investigate contradictions before editing
   - Correct or remove demonstrably stale comments
   - Report possible defects or valid constraints without erasing evidence

2. **Edit each comment**
   - Delete, tighten, correct, or retain it using the usefulness test
   - Use the shortest wording that preserves the necessary information
   - Follow explicit project conventions after establishing usefulness
   - Match local tone, syntax, casing, punctuation, placement, and formatting
   - Skip defective patterns and avoid adding comments solely for consistency

3. **Verify and report**
   - Re-read each comment beside its code and check scope and claims
   - Verify behavior and directive placement
   - Run relevant checks if tooling or generated documentation could change
   - For pasted code, return the cleaned version alone
   - Otherwise give the compact report below

## Report

- Name the target and summarize deletions and changes
- Explain which comments remain and why, allowing an empty result
- List unresolved findings with locations
- Distinguish checks run from inspection

## Examples

**Delete an obvious restatement.**

<example>

```
// increment the counter
counter++
```

→

```
counter++
```

</example>

**Delete instead of inventing rationale.**

No evidence links the three attempts to gateway failures.

<example>

```
// retry three times
for (let i = 0; i < 3; i++) { ... }
```

→

```
for (let i = 0; i < 3; i++) { ... }
```

</example>

**Delete an explanation of a standard operation.**

Explaining set membership adds no project-specific information.

<example>

```
// Use a Set for O(1) membership checks.
const seen = new Set()
```

→

```
const seen = new Set()
```

</example>

**Keep a verified constraint.**

If migration docs confirm the order, deletion would hide a corruption risk.

<example>

```
// Must run after migrate(): reads columns it adds.
// Reordering silently corrupts existing rows.
backfill(db)
```

</example>

**Preserve a functional directive.**

This comment makes the expected diagnostic part of the type test.

<example>

```ts
// @ts-expect-error -- null is not a valid user ID
loadUser(null)
```

</example>

**Match surrounding style after establishing usefulness.**

- Verify the provider limit in the documentation
- Match nearby sentence-case line comments above the affected statement

<example>

```
/* IMPORTANT: we have to cap batches at 100 because the provider rejects larger requests!!! */
sendBatch(items)
```

→

```
// The provider rejects batches over 100 items.
sendBatch(items)
```

</example>

Leave nearby comments outside the target unchanged.
