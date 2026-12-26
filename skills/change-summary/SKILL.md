---
name: change-summary
description: Generate a concise change summary from the conversation context. Focuses on features and APIs, not implementation details. Produces a copy-pasteable markdown summary.
triggers:
  - phrase: "/change-summary"
  - phrase: "change summary"
  - phrase: "summarize changes"
  - phrase: "merge request summary"
  - phrase: "PR description"
---

# Change Summary

Explain what changed and why using the project's own vocabulary.

## Context

- Use `/change-summary` before opening a merge request
- Handle "summarize changes", "write a PR description", or a branch summary
- Recognize "I need a summary for this branch"
- Write for a reviewer who has seen neither the conversation nor the diff
- Make each bullet stand alone

## Summary Protocol

- Describe features and public interfaces in terms found in the project
- Use one name per concept throughout so reviewers can find it in the codebase
- Leave files, refactoring notes, and internal method names to the diff
- Keep the entire summary under 30 lines

### Output template

<example>

`````
````markdown
## <title: max 60 chars, imperative mood>

### Purpose

- <3-5 bullets: the problem, what the change enables, why it matters>

### What changed

- <one bullet per feature or interface change, in project vocabulary>

### Examples

```<lang>
<example 1: short snippet showing usage of the new or changed interface>
```

```<lang>
<example 2: another snippet, different scenario>
```
````
`````

</example>

## Your task

1. **Collect the project's vocabulary**
   - Read the diff for types, functions, endpoints, keys, flags, and error messages
   - Find domain nouns in the README and documentation headings
   - Read `git log --oneline -30` for how past changes were phrased

2. **Analyze the context**
   - Identify features and problems solved from the conversation
   - Check the log and diffs for the full scope
   - Identify new endpoints, public interface changes, and user-facing behavior

3. **Draft the summary**
   - Name the outcome in an imperative title of at most 60 characters
   - Write 3–5 purpose bullets on the problem, gained capability, and why it matters
   - Give each feature or interface change one bullet
   - Write 2–3 copy-pasteable snippets showing public interface usage

4. **Format the output**
   - Enclose the summary in a four-backtick fence tagged `markdown` (` ````markdown `)
   - Give each snippet its own triple-backtick fence so it renders as code
   - Use the appropriate language tag, such as `http`, `json`, `bash`, `ts`, or `py`
   - Verify the line limit and omit trailing periods from bullets

5. **Rewrite any bullet that fails these checks**
   - State one fact verifiable against the diff
   - Name a project term and put identifiers in backticks
   - Use at most 14 words
   - Exclude the Plain style's banned vocabulary
   - Remove unverifiable adjectives such as "fast", "robust", "clean", "simple"

## Bad and Good Bullets

Bad (rejected):

<example>

```
- Refactored the auth stuff to be more robust
```

</example>

(Names no interface, no verifiable fact, two unverifiable adjectives.)

Good:

<example>

```
- `/auth/refresh` invalidates the old refresh token when it issues a new one
```

</example>

Bad (rejected):

<example>

```
- Wired up pagination and made the list endpoints way faster
```

</example>

(Two facts in one bullet, informal wording, unmeasured claim.)

Good:

<example>

```
- Every list endpoint accepts `cursor` and `limit`
- `limit` defaults to 25 and is capped at 100
```

</example>

## Examples

**Input**: "Summarize the auth feature I just built"

**Output**:

<example>

`````markdown
````markdown
## Add JWT authentication with refresh token rotation

### Purpose

- API clients need secure access to protected endpoints
- Server-side sessions do not scale across multiple instances
- Stateless tokens remove the need for shared session storage
- Rotation limits how long a stolen refresh token stays valid

### What changed

- `POST /auth/login` returns an access token and a refresh token
- `POST /auth/refresh` issues a new pair and invalidates the old refresh token
- Protected routes require an `Authorization: Bearer` header
- Requests without a valid access token receive `401`

### Examples

```http
POST /auth/login
{ "email": "a@b.com", "password": "..." }
```

```json
{ "access_token": "...", "refresh_token": "..." }
```

```http
GET /api/profile
Authorization: Bearer <access_token>
```
````
`````

</example>

**Input**: "PR description for the pagination changes"

**Output**:

<example>

`````markdown
````markdown
## Add cursor-based pagination to list endpoints

### Purpose

- Offset pagination skips rows, so response time grows with the page number
- Cursor pagination keeps query time constant on large tables
- Clients keep a stable position when rows are inserted during paging
- A capped `limit` prevents oversized responses

### What changed

- Every list endpoint accepts `cursor` and `limit`
- Responses carry `next_cursor`; an absent value marks the last page
- `limit` defaults to 25 and is capped at 100

### Examples

```http
GET /api/users?limit=10
```

```json
{ "data": [...], "next_cursor": "abc123" }
```

```http
GET /api/users?limit=10&cursor=abc123
```

```json
{ "data": [...], "next_cursor": "def456" }
```
````
`````

</example>
