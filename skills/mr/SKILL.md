---
name: mr
description: Create one pull or merge request, or an approved chain of them, from selected changes using GitHub CLI or GitLab CLI when available. Use when asked to open, create, or split pull requests or merge requests.
---

# MR

Submit a single request or an approved chain on GitHub or GitLab.

## Context

- Identify scope from the explicit request and conversation first
- Next consult workspace context naming the task or target branch
- Then inspect working-tree changes, the staged diff, and commits ahead of target
- Check `git status`, relevant diffs, and `git log <target>..HEAD`
- Ask if materially different scopes remain plausible

### Target precedence

1. Explicit target branch
2. Workspace context
3. Configured merge base for the branch
4. Remote's default branch

## Submission Protocol

- Proceed when the intended changes and target are clear
- Preserve unrelated work and exclude it from the submission
- Never discard changes or rewrite published commits to force a split
- Explain unsafe splits and ask how to proceed
- Use only supplied draft state, labels, reviewers, assignees, and issue links

## Your task

### 1. Offer a split

- Identify independent features, fixes, migrations, or review concerns
- For a potential chain, show each scope and target in dependency order
- Ask whether to create the chain and split only after agreement
- Create a single request if the user declines

### 2. Prepare each branch

- Target the original branch for part one and the preceding branch thereafter
- Verify each branch adds only its own changes relative to its target
- Run relevant checks before publishing
- Commit selected uncommitted changes in the repository's established style
- Push each branch explicitly to the intended remote

### 3. Write each title and description

- Invoke `change-summary` separately with only that part's diff from its target
- Use the generated heading as the title
- Use `Purpose`, `What changed`, and `Examples` as the description
- Keep at most five reviewer-relevant bullets in each of the first two sections
- Append the part marker below, including `Part 1 of 1` for a single request

<example>

```markdown
### Change chain

Part X of N
```

</example>

Keep titles and descriptions in temporary files or pass them without shell
interpolation, because the shell could execute their contents.

### 4. Choose the hosting CLI

- Detect the host from the selected Git remote
- Use `gh pr create` for GitHub or `glab mr create` for GitLab
- Check the matching CLI exists and is authenticated
- Consult its installed `--help` for the supported body-file option
- Pass source, target, title, and description explicitly to avoid prompts

If the CLI or authentication is missing, keep the prepared text. Explain the
prerequisite and give the next command. Install or authenticate only on request.

### 5. Create and verify in chain order

- Query open requests for the same source branch before creating each part
- Query again after uncertain network results before retrying to avoid duplicates
- Verify the title, source, target, and `Part X of N` marker after creation
- Keep successful requests intact if a later part fails

## Submission Summary

Use this format without a code fence.

<example>

```text
<crisp headline describing the overall changes>

1 <repo>: <request title>
<URL>

2 <repo>: <request title>
<URL>
```

</example>

### Successful requests

- Start with one crisp headline describing the changes without a `Title:` prefix
- Number every success from 1 in dependency order, even a single request
- Repeat the repository name for each entry and use the actual title and URL
- Put each URL on its own line and separate entries with a blank line
- Omit Slack blocks, duplicate summaries, targets, and part markers from the list

### Incomplete submissions

- List successful requests and explain exactly which parts remain
- Report failure without inventing entries if none succeeded
