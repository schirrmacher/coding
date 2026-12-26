---
name: shorten
description: "Compress text by deciding what the reader actually needs: extract the core claims, rank them, drop what is derivable or inert, then rewrite the survivors crisp. Three levels: tight (nothing lost), hard (default, lossy by design), core (ruthless). Applies to a file (rewritten in place), pasted text, or prior conversation context."
triggers:
  - phrase: "/shorten"
  - phrase: "shorten this"
  - phrase: "make this shorter"
  - phrase: "condense this"
  - phrase: "tighten this text"
  - phrase: "cut the filler"
  - phrase: "what can be cut here"
---

# Shorten

Shorten the selected prose once, using the requested level of information loss.

## Context

- Rewrite named files in place, subject to the recovery rules below
- Otherwise return only the shortened pasted or quoted text in chat
- With no target, use the latest substantial summary, doc, plan, or explanation
- Ask when two targets are equally plausible
- Resume normal conversation after `/shorten` finishes

## Levels

| Level | Invoke | Runs | Result |
|---|---|---|---|
| **tight** | `/shorten tight` | Step 4 only | Nothing is lost. Every claim, every section, every fact survives. |
| **hard** | `/shorten` (default) | Steps 0–4 | Lossy. Derivable and inert content is dropped, order is rebuilt. Full sentences and byte-exact headings stay. |
| **core** | `/shorten core` | Steps 0–4, ruthless | Very lossy. Only claims that change a decision survive, in whatever form is densest: fragments, bullets, tables, merged or dropped headings. |

`tight` is the level for text that must stay complete: a spec, a contract, a checklist someone works through line by line.

## Compression Protocol

### Scope and recovery

- Edit only prose, including comments and docstrings in targeted files
- Leave code, tests, and configuration alone
- At `hard` or `core`, rewrite committed, clean tracked files in place
- Show untracked or uncommitted results first and confirm before lossy overwrites
- Git can restore a committed version but cannot recover uncommitted content

### Preserve byte-for-byte

- Keep code blocks, inline code, shell commands, and file paths
- Keep identifiers, API and function names, and error strings
- Keep quotes, citations, numbers, units, and legal and license text
- Never drop negations or qualifiers such as not, never, no, only, except
- Never invent abbreviations (cfg, impl, req, fn) or replace words with arrows

### Leave at full length at every level

- Security warnings and irreversible-action confirmations
- Ordered procedures where removing connectives would make the order unclear
- Passages that would admit a second reading after compression
- Specifications, API contracts, legal text, and license text
- Changelogs and audit trails

Shorten around these passages. Even `hard` and `core` must retain them in full.

## Your task

### 0. Identify the reader

- At `tight`, go straight to step 4
- Name the reader first, because "Derivable" depends on prior knowledge
- Infer the audience from the document's purpose
- If unclear, assume a competent domain peer new to this document and report it

| Document | Likely reader |
|---|---|
| README | Someone deciding whether to use the project |
| Runbook | An operator under time pressure at 3am |
| Design document | A reviewer likely to challenge the proposal |

### 1. Extract the core

- Read the entire target before editing to find repetition across sections
- List every distinct claim on its own line for internal use only

### 2. Order by decision impact

- Lead with the claims that most affect action
- Put conclusions before derivations and constraints before rationales
- Give instructions before explanations
- Group restatements and consider the lowest-ranked claims for omission

### 3. Omit what the reader can predict

- Cut claims derivable from what remains and the reader's domain knowledge
- Cut inert claims that change no action, decision, or belief
- Keep one example per established pattern
- Drop the predictable "why" and explanations of familiar concepts
- Omit rejected options in instructions unless readers would raise them again

#### Candidates for removal

- Roadmaps like "This document describes…", transitions, and closing recaps
- Origin stories, process history, and rejected alternatives in instructions
- Cases subsumed by a single rule and qualifications the audience never faces
- Future work without an owner

#### Always retain

- The sole occurrence of a number, unit, version, path, identifier, or constraint
- Exceptions, preconditions, and negations like "don't do X" that limit permission
- Procedure ordering constraints
- Surprising claims the reader could not reconstruct
- Sources, citations, and measurements that establish credibility

### 4. Reformulate

Cut empty words like "basically" without changing the surviving claims.

- Use Plain's `Cut` and `Vocabulary` for hedges, filler, and unverifiable adjectives
- Preserve the source language, lists, Markdown frontmatter, and links
- At `tight` and `hard`, keep articles and complete grammatical sentences
- Keep headings byte-exact at both levels, including emoji, to preserve anchors
- At `core`, report any merged, rewritten, or dropped headings

Only `core` may replace comparisons with operators.

"I'd rather review three small pull requests than one large one" → "3 small PRs > 1 large".

## Report

- Work without narrating tool calls and close with the report alone
- Give before and after word counts and one line on text left uncompressed
- At `hard` and `core`, add what was dropped
- Name each dropped claim individually if a reasonable reader might want it back
- End every lossy report with the `tight` rerun line

<example>

```
412 → 138 words (−66%). Reader assumed: an operator running this service.
Dropped: origin story, rejected alternatives (read replicas, larger instance), definition of Redis.
Left uncompressed: the data-loss warning under "Rollback".
Rerun with /shorten tight to keep everything.
```

</example>

## Examples

**`hard`, content omission.** Before:

> ## Caching
>
> This section describes the caching layer and how it is configured. Some background first: when we built the service in 2023, every request hit Postgres directly, which was fine at the traffic we had then. As traffic grew we saw p99 latency creep up, and after investigation we determined the database was the bottleneck. We considered read replicas and a larger instance, but ultimately went with Redis.
>
> The cache is a Redis instance. Redis is an in-memory key-value store, which means reads are very fast. We set the TTL to 300 seconds. It's worth noting that the TTL is configurable via the `CACHE_TTL` env var if you need to change it. One thing to be careful about: the cache is not invalidated on write, so a stale read is possible for up to the TTL window.

After:

> ## Caching
>
> Reads go through Redis with a 300 second TTL, set by `CACHE_TTL`. The cache is not invalidated on write, so a read can be stale for up to one TTL window.

- Drop the history, rejected alternatives, and Redis definition
- Keep the stale-read warning because readers may expect immediate invalidation

**`core`, same input:**

> Redis cache, 300 s TTL (`CACHE_TTL`). No write invalidation, so reads stale up to 300 s.

**`tight`, prose only, nothing lost:**

> Sure! So the way that connection pooling works is that it essentially makes use of a set of already-open connections rather than performing the creation of a brand new connection for every single request that comes in.

→

> Connection pooling reuses open connections instead of creating a new one per request.

**Never compressed, at any level:**

> **Warning:** This deletes every row in the `users` table and cannot be undone. Verify a backup exists before running it.

The warning stays as written. Compressing it trades a real safety margin for four words.

## Attribution

- Style adapted from [Caveman](https://github.com/JuliusBrussee/caveman) (MIT)
- Its `lite` level roughly matches `tight`
- The content-level steps do not come from Caveman
