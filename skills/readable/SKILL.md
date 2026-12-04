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

Improve the requested code in place and give the user a brief report of the changes and validation.

## Context

- Use the file, snippet, or code reference supplied in Additional Focus and the conversation
- Read surrounding code for naming conventions, dependencies, and execution semantics
- Treat the examples as language-neutral pseudocode; use the target language's syntax when editing

## Readability Protocol

- CRITICAL: Preserve behavior, including values, conditions, evaluation order, side effects, branch precedence, and fallback behavior
- Preserve public contracts, serialized values, and observable declaration or iteration order, because callers can depend on them
- Keep edits within the requested scope, because unrelated cleanup makes the intended change harder to review
- Prefer the smallest clarifying change, because unnecessary helpers and comments add reading effort

## Your Task

### 1. Inspect

- Read the target and its surrounding code before editing, because local conventions and dependencies constrain safe changes
- Identify the specific obstacles to following the code, because applying every transformation mechanically can reduce clarity

### 2. Transform

Apply the relevant transformations below. Keep their changes consistent with the Readability Protocol.

#### Flatten Nesting

- Lift terminating branches into guard clauses, because that keeps the main path at the base indentation level
- Check match arms and destructuring fallbacks as well as ordinary branches, because a substantive exit arm can hide control flow inside a value binding
- Keep required work inside its guard before the exit, because lifting the exit alone can skip side effects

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

- Name inline literals, nested structures, or closures when they obscure the surrounding call, because separating construction from use makes the call easier to scan
- Prefer a local variable for a value used once, because it names the value without adding another place to navigate
- Use a helper when it is reused, needs a name in stack traces, or prevents renewed nesting; otherwise keep cohesive construction close to use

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
- Match the surrounding vocabulary and abstraction level, because readers carry those meanings between nearby statements
- Keep names concise where context already supplies meaning, because repeated context adds scanning effort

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

- Keep related statements together and use blank lines between signature, preparation, decision, and action, because each is a distinct reading step
- Separate long multiline signatures from their bodies and substantial expressions from following control flow, because dense preparation can hide the next decision
- Separate completed guards from subsequent work and keep compact actions together, because spacing every statement fragments the flow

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

- Default to no comments. Keep a comment only when removing it would lose useful information that cannot readily be derived from the code.
- Delete restatements, obvious explanations, decorative dividers, and conversation or edit history, because they add reading effort without information
- Ground retained comments in verified context and keep them concise. NEVER invent a rationale to rescue a redundant comment, because that gives future readers false information.
- Preserve required documentation, legal notices, and functional directives, because their obligations or effects extend beyond explaining code

Apply the same usefulness test to reasons, warnings, references, and API documentation. Judge API information from the caller's perspective, because callers need not know the implementation.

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

- Keep small enums compact, because blank lines can fragment a list that is already easy to scan
- Group larger declarations when their members form meaningful categories, because those boundaries help readers find related cases
- Order enum members, union variants, and lists of cases by domain meaning: core, supporting, then exceptional cases. Preserve observable ordering, because changing it can alter iteration, serialization, or precedence.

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

- Consolidate each case’s preparation and action when selection stays stable and moved locals are not needed afterward, because one branch then tells the whole case
- Use early returns for independent cases and explicit branches for cases that rejoin, because shared work must remain reachable
- Keep independent conditions independent, because combining them into exclusive branches can skip applicable actions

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

- Review ordering after the other transformations, because the final structure reveals which details belong together
- Place essential configuration and construction before public operations, followed by internal helpers, because readers need context before implementation details
- Arrange function bodies as configuration, guards, main work, and completion where dependencies permit, because readers can then follow the main path without jumping between concerns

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

- Review the diff against the Readability Protocol, because a clearer layout can still conceal a behavior change
- Check names, grouping, and comments for consistency with the surrounding code
- Run checks appropriate to the changes and state any gaps, because an unperformed check provides no evidence
- Report in at most three bullets covering changes, validation, and limitations

## Additional Focus

$ARGUMENTS
