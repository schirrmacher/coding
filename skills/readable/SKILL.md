---
name: readable
description: Improve code readability through clearer control flow, names, grouping, comments, and ordering. Use when asked to refactor code for clarity while preserving behavior.
triggers:
  - phrase: "/readable"
  - phrase: "improve readability"
  - phrase: "make this more readable"
  - phrase: "clean up this code"
  - phrase: "flatten nesting"
  - phrase: "refactor for clarity"
---

# Readable

Improve code readability in place and briefly report changes and validation.

## Context

- Use the file, snippet, or reference in Additional Focus or the conversation
- Read nearby code for local names, dependencies, and execution semantics
- Treat examples as pseudocode and edit in the target language

## Readability Protocol

- CRITICAL: Preserve behavior, values, conditions, and evaluation order
- Keep side effects, iteration order, branch precedence, and fallbacks intact
- Preserve public contracts, serialized values, and visible declaration order
- Stay within scope so unrelated cleanup does not obscure the requested edit
- Prefer the smallest change that clarifies the code

## Your task

### 1. Inspect

- Read the target and surrounding code before editing
- Identify specific obstacles to following the code
- Select only useful transformations, because mechanical edits can obscure intent

### 2. Transform

#### Flatten Nesting

- Lift terminating branches into guards to keep the main path at base indentation
- Check match arms and destructuring fallbacks for hidden exits
- Keep required work inside its guard before exiting to preserve side effects

<example>

Bad (rejected):

```text
value = match result {
  Success(value) {
    value
  }
  Failure(error) {
    log(error)
    return Failed
  }
}
process(value)
```

Good:

```text
if result is Failure(error) {
  log(error)
  return Failed
}

value = result.value
process(value)
```

</example>

#### Extract Inline Complexity

- Name literals, nested structures, or closures that obscure a surrounding call
- Prefer a local variable for a single use so readers can stay at the call site
- Use helpers for reuse, stack trace names, or avoiding renewed nesting
- Otherwise keep related construction close to use

<example>

Bad (rejected):

```text
emit(
  runtime,
  {
    kind: AgentEnd,
    turns: state.turn,
    status: Completed
  }
)
```

Good:

```text
agentEnd = {
  kind: AgentEnd,
  turns: state.turn,
  status: Completed
}

emit(runtime, agentEnd)
```

</example>

#### Rename for Clarity

- Replace ambiguous names with names that explain their role in context
- Match nearby vocabulary and abstraction levels to preserve familiar meanings
- Keep names concise where context already supplies meaning

<example>

Bad (rejected):

```text
fn calc(xs, r) {
  n = 0
  for x in xs {
    n += x.price * r
  }
  return n
}
```

Good:

```text
fn convertedTotal(items, exchangeRate) {
  total = 0
  for item in items {
    total += item.price * exchangeRate
  }
  return total
}
```

</example>

#### Group by Cohesion

- Keep related statements together
- Use blank lines between signature, preparation, decision, and action
- Separate long signatures from bodies and large expressions from later branches
- Separate completed guards from later work but keep compact actions together

<example>

Bad (rejected):

```text
fn selectTool(
  tools,
  requestedName
) {
  tool = tools
    .available()
    .findByName(requestedName)
  if tool is missing {
    return Unavailable
  }
  recordSelection(tool)
  return tool
}
```

Good:

```text
fn selectTool(
  tools,
  requestedName
) {

  tool = tools
    .available()
    .findByName(requestedName)

  if tool is missing {
    return Unavailable
  }

  recordSelection(tool)
  return tool
}
```

</example>

#### Keep Only Informative Comments

- Default to no comment unless readers would lose useful, non-obvious information
- Delete restatements, obvious explanations, dividers, and conversation history
- Remove edit history and keep useful comments concise
- NEVER invent a rationale, because it misleads future readers
- Preserve required documentation, legal notices, and functional directives

Apply the same test to reasons, warnings, references, and API docs.
Judge API information from the caller's perspective.

<example>

Here, the provider documentation establishes a limit of 100 items per request.

Bad (rejected):

```text
// Split items into batches of 100.
// The provider rejects requests containing more than 100 items.
for batch in items.chunks(100) {
  send(batch)
}
```

Good:

```text
// The provider rejects requests containing more than 100 items.
for batch in items.chunks(100) {
  send(batch)
}
```

</example>

#### Organize Enum-Like Declarations

- Keep small enums compact for easy scanning
- Group larger declarations by meaning so readers can locate related cases
- Order enum members, union variants, and cases as core, supporting, exceptional
- Preserve observable order to protect iteration, serialization, and precedence

<example>

Bad (rejected):

```text
enum DocumentAction {
  Save = 1
  Publish = 2
  Archive = 3
  Rename = 5
  Share = 8
  Restore = 4
  Duplicate = 6
  Export = 9
  Delete = 11
  Update = 7
  Unpublish = 10
  Purge = 12
}
```

Good:

```text
enum DocumentAction {
  Save = 1
  Update = 7
  Rename = 5
  Duplicate = 6

  Publish = 2
  Unpublish = 10
  Export = 9
  Share = 8

  Archive = 3
  Restore = 4
  Delete = 11
  Purge = 12
}
```

</example>

#### Separate Case Implementations

- Group setup with action if selection is stable and moved locals end there
- Return early for independent cases
- Use explicit branches for cases that rejoin so shared work remains reachable
- Keep independent conditions separate to avoid skipping applicable actions

<example>

Bad (rejected):

```text
if mode == Publish {
  payload = preparePublication(document)
} else {
  payload = preparePreview(document)
}

if mode == Publish {
  send(payload)
} else {
  display(payload)
}
recordCompletion()
```

Good:

```text
if mode == Publish {
  payload = preparePublication(document)
  send(payload)
} else {
  payload = preparePreview(document)
  display(payload)
}

recordCompletion()
```

</example>

#### Order Deliberately

- Review order last, once the final structure shows which details belong together
- Put configuration and construction before public operations, then helpers
- Where dependencies allow, order bodies by setup, guards, main work, completion

<example>

Bad (rejected):

```text
fn buildHeaders(token) {
  return { authorization: token }
}

baseUrl = "/profiles"

fn fetchProfile(id, token) {
  return get(baseUrl + "/" + id, buildHeaders(token))
}
```

Good:

```text
baseUrl = "/profiles"

fn fetchProfile(id, token) {
  return get(baseUrl + "/" + id, buildHeaders(token))
}

fn buildHeaders(token) {
  return { authorization: token }
}
```

</example>

### 3. Verify and Report

- Compare the diff against the Readability Protocol for behavior changes
- Check names, grouping, and comments against nearby code
- Run applicable checks and state any gaps
- Cover changes, validation, and limitations in at most three bullets

## Additional Focus

$ARGUMENTS
