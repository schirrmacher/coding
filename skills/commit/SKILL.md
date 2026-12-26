---
name: commit
description: Detect the repo's existing commit style (tense, casing, prefixes, body shape), then hand off to the commit-name skill to write a matching message and commit. Never adds Claude as co-author.
triggers:
  - phrase: "/commit"
  - phrase: "commit this"
  - phrase: "commit staged"
---

# Commit

Match the repository's commit style and delegate the commit to `commit-name`.

## Context

- Use `/commit` after staging changes, or for "commit this" or "commit staged"
- Read the repository's own history before composing a style brief

## Commit Protocol

- Override the default tense, casing, prefixes, and body shape with local style
- Keep at most five short, single-line bullets even if past bodies run long
- NEVER add `Co-Authored-By: Claude` or similar, because it misstates authorship
- Leave message composition and `git commit` to `commit-name`

## Your task

### 1. Detect the style

- Run the command below and identify the dominant pattern in the latest ~5 commits
- Summarize the conventions in one paragraph

<example>

```sh
git log -n 20 --pretty=format:'%s%n%b%n---'
```

</example>

| Feature | Look for |
|---|---|
| Tense | Imperative, past, present |
| Casing | Lowercase, sentence case, title case |
| Prefixes | Conventional Commits (`feat:`, `fix:`), ticket IDs, scopes, or none |
| Subject | Typical character count and trailing punctuation |
| Body | Absent, bullets, prose, or trailers |

### 2. Hand off to commit-name

- Invoke `commit-name` with the style brief as an override

> Use the commit-name skill. Match this repo's existing style instead of the default: <style brief>. Do not add Claude as co-author.

### 3. Verify the commit

- Run `git log -1` and check that the new subject matches its neighbors
