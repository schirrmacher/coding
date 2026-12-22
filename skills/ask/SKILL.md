---
name: ask
description: Turn a problem into an implementation-ready plan by asking one question at a time. Use when the user invokes /ask or wants to work through missing requirements before planning.
---

# Ask

Start with the problem supplied to `/ask` or already under discussion. If none is clear, ask what the user wants to solve.

## Find the next gap

Read the conversation and inspect relevant project files. Separate confirmed requirements and constraints from assumptions. Resolve anything you can verify yourself.

Consider the goal, scope, expected behavior, architecture, interfaces, edge cases, and acceptance criteria as relevant. Ask only about gaps that would change the plan or how success is judged. Start with the decision that affects the most other choices. If no such gap remains, go straight to the plan.

## Ask one question

Ask about a single decision or missing fact per turn.

- **API, architecture, or naming** — Lead with the question, then follow [propose](../propose/SKILL.md) for concrete options and a recommended pick. If this entrypoint is an installed command copy, load `propose` from the available skills instead.
- **Product or behavior** — Ask a concise question and suggest a default with a brief reason.
- **Unknown fact** — Ask directly without suggesting an answer.

Wait for the reply. A recommendation becomes a decision only when the user accepts it or delegates the choice.

Incorporate everything the reply settles, including answers to questions you haven't asked yet. Apply explicit corrections. If two requirements still conflict, ask which should govern before relying on either. Reassess the remaining gaps after each reply and skip anything already settled.

## Deliver the plan

Once all material decisions are resolved, return a self-contained Markdown plan that another person can implement without reading the conversation. Include the objective, agreed requirements, implementation approach, relevant interfaces and edge cases, and tests tied to acceptance criteria. State assumptions and any choices the user delegated.

Keep the plan proportional to the task. End with the plan. Leave implementation for a separate request.
