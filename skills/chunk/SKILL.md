---
name: chunk
description: Split current unstaged changes into balanced, dependency-ordered commits, with passing builds and tests at every step. Use when asked to chunk working-tree changes into multiple commits, optionally with a requested count.
---

# Chunk

Split unstaged work into balanced, dependency-ordered commits that pass checks.

## Context

- Use `/chunk [n]` or a request to split uncommitted changes
- Honor a supplied positive integer `n`
- Otherwise choose a count after reviewing all changes
- Explain invalid or infeasible counts and ask for an adjusted count

## Commit Protocol

- Preserve original working-tree contents while staging partial changes
- Prioritize correct dependencies and passing checks over equal size
- Avoid transitional code, empty commits, or unrelated fixes to force a count
- Use `commit` for every commit so it detects style and invokes `commit-name`

### Recovery

- Record the starting commit before staging
- Save a recoverable snapshot outside the working tree, including untracked files
- If blocked, stop and preserve both completed commits and remaining work
- Never automatically reset, amend, or rewrite earlier commits to repair a split

## Your task

### 1. Inventory changes

- Inspect `git status`, the full unstaged diff, and non-ignored untracked files
- Include deletions, renames, binary changes, and file modes
- Report an empty change set and stop
- Ask how to handle staged changes before modifying the index
- Read the changed code and surrounding interfaces before grouping

### 2. Establish the baseline

- Take the recovery snapshot before staging anything
- Read project instructions and build and test configuration
- Identify required checks and relevant tests for the affected behavior
- Build and test the starting commit in an isolated checkout
- Stop and explain baseline failures or required checks that cannot run

Report missing applicable tests as a limitation, never as passing tests.

### 3. Map dependencies

- Place types before consumers and behavior changes with their tests
- Group configuration and generated artifacts with the code they enable
- Check whether a new file can land before its consumers
- Check globs, module discovery, test collection, plugins, and build scripts
- Include dependencies by first use, because discovery may activate files early

### 4. Plan the sequence

- Group changes by purpose and order prerequisites before consumers
- Split files into hunks where useful
- Balance implementation and review effort independently of line counts
- Show each part's purpose, files or hunks, dependencies, and check commands
- Present the full sequence and proceed unless the user requested approval

### 5. Validate each part in order

- Stage only that part's files or hunks and inspect the staged diff
- Materialize the exact staged tree in an isolated checkout or temporary folder
- Exclude later work and untracked files, because they can hide missing inputs
- Run the required build and test checks there
- Regroup or reorder and retest on failure, or stop and report a blocker

### 6. Commit each validated part

- Invoke `commit` with only that part staged
- Verify the resulting tree matches the one tested
- If hooks changed the tree, validate the resulting commit before continuing
- Repeat validation and commit for each remaining part

### 7. Verify the sequence

- Confirm the intended commit count
- Compare the combined diff with the snapshot, including additions and modes
- Check final file contents and confirm no intended changes remain uncommitted
- Remove only workflow-created temporary artifacts after verification
- Retain the recovery snapshot while anything remains unresolved

## Output

- List commit hashes and subjects in order with build and test results for each
- If interrupted, identify completed parts, remaining changes, and the blocker
- Do not push
