---
name: humanize
description: Review code or changes for how much a maintainer must learn and remember to understand them. Use when asked to challenge domain names, design patterns, or abstraction boundaries and show a simpler design.
---

# Humanize

**How much does a human need to understand to reason about this code?**

## Context

- Use the file, function, snippet, or diff supplied to `/humanize`
- Otherwise review the current task's changes
- If unclear, inspect staged, unstaged, and relevant untracked files
- Ask for a target if none is identifiable
- Read callers, tests, and comparable code for intent and local vocabulary

## Review Protocol

- Review and recommend by default
- Edit only on explicit request and stay within scope
- Preserve behavior and public contracts when editing
- Report any edits and how you verified them
- For diffs, distinguish new concepts from what the reader already had to know

## Your task

1. **Find the simple idea**
   - Explain the outcome in one plain-language sentence
   - Use the words of someone who needs the behavior
   - Leave out implementation details

2. **Think like a reader**
   - Assume a skilled developer who knows the domain but is new to the code
   - Follow one concrete operation from its entry point
   - Predict behavior at each call site before checking its definition
   - Note surprises and what the reader must learn and remember across calls
   - Compare expected and actual edit sites for a plausible rule change

3. **Challenge every scoped part**
   - Cover every meaningful component, function, type, and abstraction
   - Ask **what would become harder to understand if this disappeared?**
   - Use the questions below to locate unnecessary mental work

   | Concern | Check |
   |---|---|
   | Naming | Trace values across boundaries. Flag synonyms for one meaning or a name hiding multiple meanings. |
   | Patterns | Where do custom conventions break familiar project or language expectations? |
   | Boundaries | Which rules have several owners? What must callers reconstruct or remember? |
   | Depth | Trace the definitions needed for one answer. Which layers only forward or rename? Where can a reader stop? |

4. **Reconstruct the simplest design**
   - Express the core idea with familiar names and one owner per rule
   - Trace the same operation and rule change through this design
   - Explain what readers can predict or safely forget
   - Keep meaningful distinctions and useful boundaries even if they add code

### Example of a forwarding layer

<example>

- Trace `sendReceipt` through `dispatchNotice` and `deliverMessage`
- Ask whether each name represents a distinct decision
- Keep a mail adapter that hides retries even if forwarding adds nothing

</example>

## Output

Use these four sections in order. Keep straightforward judgments brief.

### Core idea

- Give the one-sentence explanation

### Walkthrough

- Give each meaningful part a heading with its name and source location
- Explain its role and what readers must know
- Choose **Keep**, **Simplify**, **Rename**, **Merge**, or **Remove** using code evidence
- Give a concrete alternative or explain how keeping it helps readers
- Check coverage and spend detail where readers must connect several ideas

### Simpler design

- Show how parts fit together with a short example or sketch when helpful

### Recommendation

- Rank changes by how much easier they make the code to understand and modify
- If the current design is clearest, explain why and recommend keeping it
