---
name: deepcopy
description: Port or reimplement a reference codebase into the current project, tests-first. Copies and expands the reference's tests as stubs, derives pseudo-code from the reference, implements bottom-up until every test passes, then audits the finished port against the reference and iterates. Use when reimplementing code from another repo or language.
triggers:
  - phrase: "/deepcopy"
  - phrase: "port this"
  - phrase: "reimplement this"
  - phrase: "port from"
  - phrase: "port the reference"
---

# Deepcopy

Port a reference implementation into the current project, tests first.

## Context

- Use `/deepcopy <path-or-url-to-reference>` for a repo, module, file, or snippet
- Handle "port this" and "reimplement this from `<repo>`"
- Use `/deepcopy` for cross-language ports, framework changes, and vendoring
- Use `/reduce` for simplifying existing code and `/propose` for design options

## Porting Protocol

- Let reference tests define "done" and extract the algorithm from the code
- Match target idioms and keep the port as simple as the behavior permits
- Run all four stages in order, exposing each checkpoint for review
- Derive pseudocode before implementation to avoid transcribing the source
- Map every reference function to a location or an explicit omission

### Missing capabilities and dependencies

- Stop if the target lacks a capability or a new dependency seems necessary
- Apply this rule during both design and implementation
- Compare direct implementation, adding dependency X, or accepting a gap
- Explain tradeoffs and wait for the user's choice before proceeding
- Record each chosen substitution in a table

## Your task

### 1. Build the test suite and stubs

- Translate every reference test into the project's language and test idiom
- Preserve test intent and exact assertions where possible
- List and add missing edge, boundary, anchoring, and target-specific cases
- Audit with `/deeptest` for purpose, behavior names, API focus, and setup noise
- Fix problems before implementing, because these tests define the contract

Define only the public types, signatures, and module exports. Stub all bodies
with `todo!()`, `throw new Error("unimplemented")`, or `pytest.fail(...)`.

**Checkpoint** — Build successfully and confirm tests fail on the markers.
Report the reference test files ported and the tests added.

### 2. Derive pseudocode

- Apply `/reduce` per function to name its purpose, core steps, and minimal state
- Drop source-specific setup and comment each recipe above its stub marker
- Label blocks 1:1 for search, for example `// mirrors <Module>.<function>`
- Group merged functions under separate subheadings inside the shared body
- Give each omitted function a one-line `not ported: <reason>` note

**Checkpoint** — Confirm the build passes, tests still fail as expected,
and each function has a labeled home or `not ported` note.

### 3. Implement bottom-up

- Replace stubs layer by layer so each layer can be tested independently
- Match neighboring code and project conventions
- Run the suite after each layer and name newly passing tests
- Stop for new dependencies or library gaps under the porting protocol

**Checkpoint** — Verify all ported and additional tests, build, lint, and format.

### 4. Audit against the reference

- Re-read the reference end to end
- Tabulate each symbol, port location, divergence or simplification, and verdict
- Use faithful, justified, gap, or bug as the verdict
- Add a failing test for each gap before fixing it
- Justify intentional simplifications and correct other divergences

**Checkpoint** — Repeat until all findings are resolved and the full suite passes.

## Output Shape

<example>

```markdown
## Stage 1: Tests
- Ported: <reference test files> → <target test files>
- Added: <new test>, covering <edge case>

## Stage 2: Reference to port mapping
| Reference symbol | Port location | Notes |
|---|---|---|
| <Module.fn> | <file:fn> | mirrors / collapsed-into / not ported: <reason> |

### Substitutions
| Reference feature | Target substitution |
|---|---|
| <feature with no analogue> | <open-coded equivalent> |

## Stage 3: Test-pass progression
1. After <layer>: <n> tests pass
2. After <layer>: <n> tests pass

## Stage 4: Audit findings
| Reference symbol | Port location | Divergence / simplification | Verdict |
|---|---|---|---|
| <Module.fn> | <file:fn> | <none / what changed> | faithful / justified / gap / bug |
```

</example>

## Example

**Input**: `/deepcopy ~/dev/opengrep/libs/aliengrep` (OCaml), reimplemented as Rust `crates/agentwerk/src/codegrep/`

**Output** (compressed across the four stages):

<example>

````markdown
## Stage 1: Tests
- Ported: `Unit_Pat_parser.ml`, `Unit_Match.ml` → `unit_pat_parser.rs`, `unit_match.rs` (21 tests)
- Added: `test_pure_ellipsis` boundary at end-of-input; case-insensitive backreference
- Public API stubbed: `Conf`, `Token`, `Node`, `Pattern`, `Match`; every body `todo!()`
- Checkpoint: `cargo test -p agentwerk codegrep` builds, 21 tests fail with `todo!`

## Stage 2: Reference to port mapping
| Reference symbol | Port location | Notes |
|---|---|---|
| `Pat_lexer.compile`/`read_string` | `token.rs:tokenize_*` | one hand-rolled scanner, no regex |
| `Pat_parser.parse_seq_until` | `ast.rs:parse_seq_until` | cursor instead of return-rest tuple |
| `Pat_compile.to_regexp` + helpers | `matcher.rs:search/match_seq/match_node` | collapsed; recursive descent |
| `Pcre_util.*`, `Log_aliengrep.*` | none | not ported: PCRE escaping / debug logging |

### Substitutions  (escalated to user: "open-code, do not add a PCRE crate")
| Reference feature | Target substitution |
|---|---|
| `(?&name)` subroutine recursion | direct function recursion |
| `\g{N}` backreference | `MetavarEnv` lookup + byte-range compare |
| `\b` word boundary | `not_in_word(left, right)` token-adjacency check |

## Stage 3: Test-pass progression
1. After `Conf::check`: 2 conf tests pass
2. After tokenizer + parser: 8 parser tests pass
3. After matcher: all 21 pass; `clippy` + `fmt` clean

## Stage 4: Audit findings
| Reference symbol | Port location | Divergence / simplification | Verdict |
|---|---|---|---|
| `Pat_compile.long_ellipsis_pat` | `matcher.rs:match_ellipsis` | dropped `(?:\n WS)??` padding | justified, because the target tokenizer emits `Newline` directly |
| `Pat_compile.def_not_in_word` | `matcher.rs:not_in_word` | none | faithful |
| `Match.search` overlap handling | `matcher.rs:search` | zero-width guard added | gap, covered by `test_pure_ellipsis` |
````

</example>

## Additional Focus

$ARGUMENTS
