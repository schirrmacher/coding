---
name: weird
description: Rewrite wording that obscures its point through strange word choices, slang, forced metaphors, awkward idioms, or an unsuitable register. Use when text sounds weird, unnatural, overly clever, vague, or hard to understand and the user wants clearer phrasing without changing the intended meaning.
---

# Weird

Rewrite oddly formulated prose so its point is immediate.

## Context

- Start with the named file or passage
- Otherwise use text pasted or quoted in the request
- For "sounds weird," use the most recent substantial prose in the conversation
- Ask for the target if several candidates are plausible

## Wording Protocol

- Keep the original language, claim, emphasis, and deliberate voice
- Preserve accurate technical terms, project vocabulary, and proper names
- Retain facts, qualifications, negations, examples, and logical relationships
- Preserve Markdown structure, links, code, commands, paths, and identifiers
- Keep quoted text and citations intact

## Your task

1. **Recover the intended point**
   - Read the sentence in context
   - If two meanings fit, state the ambiguity and ask what the author means
   - Avoid unsupported explanations, because they can change the author's position

2. **Find what obscures the point**
   - Check for slang, internet expressions, and shifts in register
   - Look for unusual or invented words where familiar ones are more exact
   - Flag forced metaphors, jokes, and idioms that readers must decode
   - Identify vague wording or awkward syntax chosen for effect

3. **Repair the smallest passage**
   - Prefer direct, familiar, specific language
   - Fix the phrase or sentence before rewriting a paragraph
   - Keep personality that reads clearly and avoid shortening for its own sake
   - Read the result in context

4. **Deliver the rewrite**
   - Edit a named file in place and report the file and formulations changed
   - Return a rewritten passage in chat without a preamble
   - Add a short note only for ambiguity or a deliberate choice needing input

## Examples

> Let's yeet the old compatibility layer once clients catch up.

becomes:

> Remove the old compatibility layer once clients have upgraded.

> The parser spelunks the response for a usable identifier.

becomes:

> The parser searches the response for a usable identifier.

> The proposal is kind of giving temporary fix energy.

is ambiguous. Ask which weakness makes the proposal seem temporary instead of inventing one.
