---
name: humanize
description: Review code or changes for how much a maintainer must learn and remember to understand them. Use when asked to challenge domain names, design patterns, or abstraction boundaries and show a simpler design.
---

# Humanize

**How much does a human need to understand to reason about this code?**

Review and recommend by default. Edit only when explicitly asked. When editing, stay within scope, preserve behavior and public contracts, and report what changed and how you verified it.

## Target

Use the file, function, snippet, or diff supplied to `/humanize`. Otherwise, review the current task's changes. If those are unclear, inspect staged and unstaged changes and relevant untracked files. Ask for a target if none is identifiable.

Read surrounding callers, tests, and comparable code to establish intent and local vocabulary. Keep the walkthrough focused on the target. For a diff, distinguish what the change asks the reader to learn from what they already needed to know.

## Review

### 1. Find the simple idea

Explain the outcome in one plain-language sentence. Use the words someone who needs the behavior would use. Leave out the machinery that delivers it.

### 2. Think like a reader

Assume a competent developer who knows the domain and is seeing this implementation for the first time. Follow a concrete operation from its entry point. Before opening each definition, predict what it does from the call site. Check that prediction against the implementation.

Notice what the reader must learn, what they must remember across calls, and where their expectations break. Pick a plausible change to a rule and compare where the reader would look first with where they would actually need to edit.

### 3. Challenge every scoped part

Account for each meaningful component, function, type, and abstraction. Ask **what would become harder to understand if this disappeared?**

- **Naming.** What distinction does each new term express? Trace the same value across boundaries. Flag synonyms that suggest a change in meaning where none occurs, and shared names that conceal different meanings.
- **Patterns.** What can a reader predict from a familiar project or language pattern? Where does the implementation break that expectation or make them learn a custom convention?
- **Boundaries.** Which rule does this part own? What can its callers safely forget? Look for rules split across several owners and details callers still have to reconstruct.
- **Depth.** Trace the definitions a reader must open to answer one question. Show where a layer merely forwards or renames something, and where a clear contract lets the reader stop.

For example, if `sendReceipt` forwards through `dispatchNotice` and `deliverMessage`, check whether those names represent distinct decisions. A mail adapter that hides provider retries can be worth keeping even when the forwarding functions add nothing.

### 4. Reconstruct the simplest design

Start from the core idea. Express it using familiar names and give each rule a clear owner. Walk the same operation and proposed rule change through this design. Explain what the reader can now predict or safely forget. Preserve meaningful domain distinctions and any boundaries that make reasoning easier, even if they add code.

## Output

Use these four sections in order.

- **Core idea** — Give the one-sentence explanation.
- **Walkthrough** — Give every meaningful scoped part a heading with its name and source location. Explain its role and what the reader must know. Choose **Keep**, **Simplify**, **Rename**, **Merge**, or **Remove** and justify the judgment with code evidence. For changes, give a concrete alternative. For keeps, say what the abstraction makes easier to understand.
- **Simpler design** — Show how the parts fit together. Use a short code example or structural sketch when it clarifies the difference.
- **Recommendation** — Rank changes by how much easier they make the code to understand and modify. If the current design is already the clearest, say why and recommend keeping it.

Keep straightforward judgments brief. Spend detail where the reader has to follow several definitions or hold multiple ideas in mind. Check the walkthrough against the full scope before finishing.
