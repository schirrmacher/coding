---
name: ask
description: Turn a problem into an implementation-ready plan by asking one question at a time. Use when the user invokes /ask or wants to work through missing requirements before planning.
---

# Ask

Turn the user's problem into an implementation-ready plan, one question at a time.

## Context

- Use the problem supplied to `/ask` or already under discussion
- Ask what to solve if the problem is unclear
- Read the conversation and inspect relevant project files
- Separate confirmed requirements and constraints from assumptions
- Resolve anything you can verify yourself

## Question Protocol

- Ask only about gaps that affect the plan or how success is judged
- Ask about one decision or missing fact per turn
- Wait for a reply before moving on
- Treat recommendations as open until the user accepts or delegates the choice

| Gap | Response |
|---|---|
| API, architecture, naming | Lead with the question, then follow [propose](../propose/SKILL.md) for options and a recommendation |
| Product or behavior | Suggest a default and briefly explain why |
| Unknown fact | Ask directly without suggesting an answer |

For an installed command copy, load `propose` from the available skills.

## Your task

1. **Find the next gap**
   - Check the goal, scope, expected behavior, and acceptance criteria
   - Consider relevant architecture, interfaces, and edge cases
   - Start with the choice that affects the most other decisions
   - Go straight to the plan when no material gaps remain

2. **Resolve each decision**
   - Apply explicit corrections and everything the reply settles
   - Include answers to questions you have yet to ask
   - Ask which requirement governs before relying on conflicting instructions
   - Reassess after each reply and skip settled issues

3. **Deliver the plan**
   - Write a self-contained Markdown plan proportional to the task
   - State the objective, agreed requirements, and implementation approach
   - Cover relevant interfaces, edge cases, and tests tied to acceptance criteria
   - Identify assumptions and delegated choices
   - End with the plan and leave implementation for a separate request
