---
name: propose
description: Present 1-3 design options as concrete code so the user can feel the choice before any implementation begins. Works for code APIs and architectural designs. For naming requests, scans project conventions and returns a ranked list of 3-10 candidate names with a pick recommendation.
triggers:
  - phrase: "/propose"
  - phrase: "propose options"
  - phrase: "design proposal"
  - phrase: "what are the options"
  - phrase: "show me a few options"
  - phrase: "propose a name"
  - phrase: "propose an architecture"
---

# Propose

Present concrete design options before implementation and recommend one.

## Context

- Accept `/propose <design question>`
- Support `/p <design question>` and `/prop <design question>` as aliases
- Offer alternatives when several designs are viable
- Skip trivial designs or cases with only one reasonable option
- Infer the closest mode unless the interpretations diverge widely

Clarify an ambiguous design question before drafting.

| Mode | Typical requests | Artifact |
|---|---|---|
| Code / API (default) | "what's the best way to..." or "how should I design..." | Caller usage |
| Architecture | "propose an architecture", "how should we structure…", "service boundaries", "data flow", "how should this be structured", "where should X live" | ASCII diagram or file tree |
| Naming | "propose a name", "what should we call…", "rename…", "name ideas", "suggest a name", "what should we call this", "propose a name for…" | Ranked names |

## Proposal Protocol

- Make the choice clear from the artifacts alone
- Show 1–3 distinct code or architecture options and drop weaker alternatives
- Expand "Option N" into the descriptive label `Option N: <what it is>`
- Put essential tradeoffs inside the snippet as a one-line `// comment`
- Omit tradeoff paragraphs and supporting prose

### Naming output

Give 3–10 ranked candidates as plain bullets without notes.

<example>

```
## Names for <thing>

- `candidateName`
- `anotherName`
- `yetAnotherName`

**Pick:** `recommendedName`, deciding factor.
```

</example>

## Your task

1. **Frame the design**
   - Add one opening line only when the artifacts leave the subject unclear
   - Identify the language, framework, and libraries
   - Check existing solutions and match local patterns unless divergence is justified
   - Keep each option idiomatic to the stack

   | Stack | Prefer |
   |---|---|
   | React | Hooks and composition before class wrappers |
   | Go | Small interfaces and errors as values, without exceptions |
   | Rust | Traits and ownership before runtime checks |
   | TypeScript | Discriminated unions before string enums |
   | Python | Context managers, dataclasses, and async in an async stack |

2. **Generate distinct alternatives**
   - Vary meaningful design decisions beyond cosmetics
   - For names, search casing, abbreviation, and prefix and suffix families
   - Check `xFor`, `xBy`, `handle*`, and `on*` and match unless asked to diverge

   | Mode | Decisions to vary |
   |---|---|
   | Code | Positional arguments, options object, builder. Sync, streaming, callback. Function, class, module. Explicit config, convention, inference. General or specialized interfaces. |
   | Architecture | Monolith or services. Sync calls, queues, event streams. Shared or per-service stores. Library, sidecar, service. |
   | Naming | Verb or noun first, domain or generic, suffix family or bare name |

3. **Show the options and pick**
   - Put the caller snippet or structural sketch directly under each numbered label
   - For naming, give only the candidate list before the recommendation
   - Close with **Pick:** and one line naming the choice and deciding factor

## Examples

**Input**: `/propose how should the new HTTP client handle retries?`

**Output**:

<example>

````markdown
## HTTP retry handling

### Option 1: Inline per call

```ts
const user = await client.get('/users/1', {
  retry: { attempts: 3, backoff: 'exponential' }, // repeated at every call site
})
```

### Option 2: Configured at construction

```ts
const client = new HttpClient({
  retry: { attempts: 3, backoff: 'exponential' }, // one policy per client
})

const user = await client.get('/users/1')
```

### Option 3: Default with per-call override

```ts
const client = new HttpClient({ retry: { attempts: 3 } })

const user = await client.get('/users/1')
const report = await client.get('/reports/heavy', { retry: { attempts: 0 } })
```

**Pick:** Default with override. Most calls stay terse; outliers opt out without a second client.
````

</example>

**Input**: `/propose API for feature flag checks in TypeScript`

**Output**:

<example>

````markdown
## Feature flag API

### Option 1: Single function, string key

```ts
if (isEnabled('checkout.v2', { userId })) { // typos silent until runtime
  renderCheckoutV2()
}
```

### Option 2: Generated flag constants

```ts
import { Flags } from './flags.gen' // needs a codegen step in the build

if (Flags.CheckoutV2.isEnabled({ userId })) {
  renderCheckoutV2()
}
```

**Pick:** Generated constants if codegen already runs; otherwise string key with a lint rule pinning valid names.
````

</example>

**Input**: `/propose a name for the function that resolves a user's effective permissions across roles and overrides`

**Output**:

<example>

````markdown
## Names for permission resolution function

- `effectivePermissionsFor`
- `resolvePermissions`
- `computeEffectivePermissions`
- `permissionsFor`
- `mergedPermissionsFor`

**Pick:** `effectivePermissionsFor`, which names the concept and fits the `rolesFor` / `overridesFor` suffix family.
````

</example>

**Input**: `/propose an architecture for the new ingestion pipeline`

**Output**:

<example>

````markdown
## Ingestion pipeline architecture

### Option 1: Single service, in-process stages

```
[ HTTP intake ] → [ validate → enrich → persist ]  (one service)
                                     ↓
                                 Postgres
// slow enrichment blocks intake; no failure isolation
```

### Option 2: Queue between intake and processing

```
[ HTTP intake ] → SQS → [ worker: validate → enrich → persist ] → Postgres
// intake acks fast, workers scale; a queue to operate
```

### Option 3: Stage-per-service with a queue between each

```
[ intake ] → Q1 → [ validate ] → Q2 → [ enrich ] → Q3 → [ persist ] → Postgres
// each stage scales/fails alone; three services + three queues to own
```

**Pick:** Queue between intake and processing. It decouples intake from variable enrichment cost without the tax of stage-per-service; split further later if one stage bottlenecks.
````

</example>

**Input**: `/propose how to expose pagination on the list endpoints`

**Output**:

<example>

````markdown
## Pagination shape

### Option 1: Offset + limit

```http
GET /api/users?offset=40&limit=20
```

```json
{ "data": [], "total": 1284 }
```

### Option 2: Cursor

```http
GET /api/users?limit=20&cursor=eyJpZCI6NDB9
```

```json
{ "data": [], "next_cursor": "eyJpZCI6NjB9" }
```

**Pick:** Cursor. The list endpoints are append-mostly feeds; nobody needs random-access paging and the perf curve stays flat.
````

</example>
