---
name: commit-name
description: Generate a short, crisp commit message and commit staged files. Summarizes what changed in imperative mood with a concise subject and brief body.
triggers:
  - phrase: "/commit-name"
  - phrase: "write a commit message"
  - phrase: "commit message"
  - phrase: "commit changes"
---

# Commit Name

Write a concise message from the conversation and commit the staged changes.

## Context

- Use `/commit-name` after staging changes
- Handle "commit changes" or "write a commit message"
- Recognize "commit this" or "save my work"

## Message Protocol

### Subject

- Describe the outcome in one lowercase line of at most 50 characters
- Use the imperative "add feature" in place of "added feature"
- Omit scope prefixes, emojis, and the trailing period

### Body

- Explain only what the diff leaves unclear, especially why the change matters
- Keep the body to five bullets at most
- Express one change per single-line bullet of at most 80 characters
- Split or cut long bullets instead of wrapping or nesting them
- Avoid multi-clause sentences

### Message format

<example>

```
<subject>

- <change 1>
- <change 2>
- <change 3>
```

</example>

## Your task

1. **Read context**
   - Review the conversation for what changed and why
   - Check `git diff --staged` to see what will be committed

2. **Compose the message**
   - Write the subject and up to three body bullets
   - Use fewer bullets when the diff speaks for itself
   - Use natural language in both subject and body where meaning stays clear
   - Drop CLI prefixes such as `--` and describe the option as a flag

3. **Commit**
   - Run `git commit` with the composed message
   - Omit co-author lines and coding agent attribution

## Examples

### User added input validation to a form component

<example>

```
add input validation to signup form

- reject emails without domain
- show inline error on blur
```

</example>

### User fixed a race condition in the cache layer

<example>

```
fix race condition in cache invalidation

- guard concurrent writes with mutex
- add staleness check before serve
```

</example>

### User added the `--instruction` research direction flag

<example>

```
add instruction research direction flag
```

</example>
