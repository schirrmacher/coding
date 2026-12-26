---
name: align
description: Rewrite scoped code, documentation, or other artifacts to match the style of their surroundings. Use when asked to make a target fit established project conventions or read like neighboring work.
---

# Align

Match the selected material to its surroundings and report the changes.

## Context

- Use the file, section, snippet, or artifact selected in chat or Additional Focus
- Treat the entire explicit selection as editable, including pre-existing material
- Default to the current task's changes when the user gives no target
- If unclear, inspect staged and unstaged changes and relevant untracked files
- Ask if still unsure, because unrelated changes may be present

## Alignment Protocol

- CRITICAL: Keep behavior, public contracts, facts, meaning, and qualifications
- Edit only the target, because its surroundings serve as the reference
- Skip moves or renames that need outside edits to avoid broken references
- Keep intentional differences and material that already fits

## Your task

1. **Identify the common style**
   - Read the surrounding material and find peers elsewhere in the project
   - Compare warnings, grouped tests, or slides with peers of similar depth
   - Follow explicit project guidelines first
   - Prefer recurring patterns in close examples, because outliers can mislead
   - Keep an existing local pattern when comparable examples disagree

2. **Rewrite the target**
   - Edit files in place or return rewritten snippets in chat
   - Rewrite as much of the target as needed to match the conventions you found
   - Check dependencies before moves to preserve initialization and side effects

   | Material | Match |
   |---|---|
   | Code | Names, placement, order, groups, abstractions, control flow, error handling, comments, formatting |
   | Documentation | Vocabulary, tone, phrasing, structure, formatting, sentence and section length, depth |
   | Other artifacts | Organization, naming, visual hierarchy, layout, presentation, labels, grouping, order |

3. **Verify and report**
   - Read or preview the result beside its peers and check what stands out
   - Confirm that the rewrite stayed within scope and preserved behavior and meaning
   - Run relevant checks
   - Cover changes, verification, and justified deviations in up to three bullets

## Additional Focus

$ARGUMENTS
