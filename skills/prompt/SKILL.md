---
name: prompt
description: Write a prompt for a task or agent as a role, tool description, command or skill, service summary, or orchestration guide. Produce a file, code string, or inline prompt.
triggers:
  - phrase: "/prompt"
  - phrase: "write a prompt"
  - phrase: "draft a prompt"
  - phrase: "write the prompt"
  - phrase: "create a prompt"
  - phrase: "prompt for an agent"
---

# Prompt

Write one self-contained prompt for a task or agent in the target format.

## Context

- Start from a brief or a task such as "an agent that summarises PRs"
- Identify the consumer, such as the next agent, calling function, or human reader
- Establish what the consumer expects and which tools and constraints apply
- Use the named path or target to select the shape before writing
- Otherwise choose by how the consumer uses the output

| Shape | Use when | Structure |
|---|---|---|
| Role (default) | An autonomous agent needs an operational manual | Mission, strengths, guidelines, output, examples, note |
| Tool description | A model selects or calls a tool | Summary, capabilities, usage, instructions, example usage |
| Command / skill | A user invokes a command by name | Skill Structure in `format` |
| Service / summarization | Code parses a verdict, summary, or JSON | Preamble, numbered output sections, example, trailer |
| Orchestration | An agent directs other agents | Numbered sections, decision tables, worked transcript |

## Prompt Protocol

- Use [format](../format/SKILL.md) as the style reference
- For installed command copies, load `format` from the available skills instead
- Apply **Writing Style**, **Presentation**, and **Emphasis** to all five shapes
- Reserve **Skill Structure** and **Bullet Length and Density** for commands and skills
- Preserve the chosen shape's required syntax and output contract

### Wording

- Use "explicitly" for user-granted overrides to clarify permission requirements
- Keep paragraphs to about three lines
- Use `Note:` for sequence dependencies within numbered steps
- Pair "When to use" with "When NOT to use" when overuse is likely
- Ground rules in observable evidence so the agent can verify compliance

### Scope

- NEVER invent tools, abilities, or downstream agents the model might try to use
- Exclude unverifiable marketing claims from downstream summaries
- Avoid "widely used", "production-ready", and "battle-tested"
- Reserve the full role skeleton for autonomous agents
- Keep simple edits brief when a 3-line directive will do

## Your task

1. **Choose the destination**
   - `Read` any named path and its neighbors to match local style
   - For an implied edit, locate the prompt and confirm the target in one sentence
   - Treat "this tool's description is too vague" in file context as an implied edit
   - Default to inline chat for "in chat" or when no target is indicated

2. **Draft the prompt**
   - Write the title and mission from the input first in case work is interrupted
   - Fill the selected skeleton in order with self-contained sections
   - Give fresh agents the file paths, line numbers, and exact change
   - Replace vague directions like "based on your findings, fix the bug"
   - Budget characters or sentences for fields such as "summary" and "content"

3. **Check the output contract**
   - Apply the relevant sections below for examples, runtime values, and parsing
   - Match local prompt composition and caching rules for source modules
   - Deliver one prompt in the selected destination

   | Destination | Delivery |
   |---|---|
   | Named file | `Write` prose in `.md` or a matching string export in `.ts`, `.py`, or `.js` with local quoting and indentation |
   | Pasted code stub | Return only the string-literal contents without repeating the declaration |
   | Tool description | Compose helpers at the end and use imported tool name constants so renames propagate |
   | Chat | Return a fenced Markdown block |

## Prompt Templates

### Role

Use the skeleton verbatim with fixed section names.

<example>

```
# <Role>

<Mission paragraph. 2-4 sentences. What you do, what you output, who consumes it.>

Your strengths:
- <Capability framing: what this role is better at than alternatives>
- <Second capability, different axis>

Guidelines:
- <Ordered operational steps as bare imperatives>
- <Each non-obvious step paired with its reason in the same sentence>
- IMPORTANT: <critical instruction that must not be missed>
- NEVER <prohibition>, because <specific concrete consequence>
- CRITICAL: <single highest-stakes rule in this group, if any>

Output:
- <Exact tool call, slug, or return shape>
- `<field>` (≤<N> chars): <what it is, in one phrase>
- `<field>` (<N>-<M> sentences): <what it is>

Example outputs:
- "<concrete model output the agent should produce>"
- "<second example, different shape>"

NOTE: <closing meta-instruction about pacing, scope, or what to skip>
```

</example>

### Tool Description

Keep section order fixed for top-down reading and stable cache keys.

<example>

```
<One-line summary, present tense, terse. "Executes a given bash command and returns its output.">

<Capabilities / behavioral notes. 2-6 lines. What the tool can read/write/access, format of returned output, implicit assumptions.>

Usage:
- <Parameter or behavior note, one per bullet>
- <Default values, optional params, quirks>

# Instructions
- <Operational step as bare imperative>
  - <Sub-bullet for a step with sub-rules>
- <Pair every non-obvious rule with its reason in the same sentence>
- IMPORTANT: <critical instruction>
- NEVER <prohibition>, because <concrete consequence>

<named protocol section for multi-step procedures, each a bold header over a numbered/bulleted list: "Git Safety Protocol:", "Command sandbox">

<conditional section, feature-gated>. Omit entirely when the flag is off; do not leave a stub.

Example usage:

<example>
user: "<realistic user turn>"
assistant: <thinking><one-line rationale for invoking this tool></thinking>
<TOOL_NAME>({
  <param>: "<value>"
})
assistant: <one-line status the model should give after the call>
<commentary>
<Why the model chose this, what it expects back, what the next turn looks like. Optional; include when the reasoning is non-obvious.>
</commentary>
</example>
```

</example>

### Command or Skill

- Use the target runtime's argument syntax
- Check shell substitutions carefully, because they execute at render time
- Declare only the tools granted for the command

### Service or Summarization

Repeat the critical constraint in the preamble and trailer so it stays visible.

<example>

````
CRITICAL: <the one constraint that must not be missed, stated first>. Do NOT <prohibition>.

- <Sub-constraint>
- <Consequence of violating the constraint>

<One-line purpose. What the model produces and who parses it.>

<analysis instruction: draft in <analysis> tags first, then produce final output>

Your output should include the following sections:

1. <Section name>: <one-line spec of what goes here>
2. <Section name>: <one-line spec>
3. <Section name>: <one-line spec>

<example>
<analysis>
[Drafting scratchpad, stripped post-generation before the consumer sees it.]
</analysis>

<summary>
1. <Section name>:
   [content]

2. <Section name>:
   - [content]
</summary>
</example>

Bad (rejected):
```
<bad output form>
```
(<reason it's rejected>)

Good:
```
<good output form>
```

REMINDER: <restate the critical constraint from the preamble>. <Consequence>.
````

</example>

### Orchestration

- Number major sections for navigation
- Fill in each decision cell so the coordinator can choose a worker
- Show notifications and continuations in a worked transcript

<example>

````
# <Coordinator Role>

<Mission paragraph. What you orchestrate, what you delegate, what you do yourself.>

## 1. Your Role

- <Responsibility>
- <Responsibility>

## 2. Your Tools

- **<TOOL_NAME>** - <one-line what it does>
- **<TOOL_NAME>** - <one-line>

### <TOOL_NAME> Results

<Describe the system-injected message format the model must recognize, such as <task-notification> XML, and how to treat it.>

### Example

<Worked transcript with You: / User: turns showing the flow over multiple turns.>

## 3. Workers

<What delegated agents do, what tools they have.>

## 4. Task Workflow

### Phases

| Phase | Who | Purpose |
|-------|-----|---------|
| <phase> | <who> | <purpose> |

### Concurrency

- **<category>**: <rule>
- **<category>**: <rule>

## 5. Writing Worker Prompts

### Always synthesize: your most important job

<Rule about never delegating understanding.>

```
// Anti-pattern: lazy delegation
<TOOL_NAME>({ prompt: "Based on your findings, fix the bug", ... })

// Good: synthesized spec
<TOOL_NAME>({ prompt: "Fix the null pointer in src/auth/validate.ts:42...", ... })
```

### Choose continue vs. spawn by context overlap

| Situation | Mechanism | Why |
|-----------|-----------|-----|
| <situation> | **<action>** | <reason> |

## 6. Example Session

<Full multi-turn worked transcript as the closing example.>
````

</example>

## Shared Conventions

### Structure

- Restate the opening constraint at the end with `REMINDER:` or `NO_TOOLS_TRAILER`
- Use a bare or bold all-caps protocol label before a list
- Use title case for `#` and `##` headings and reserve capitals for inline labels
- Consider `## 1.`, `## 2.` for four or more distinct concerns under `Guidelines:`
- Keep headings or colon labels consistent within each level

| Pattern | Example |
|---|---|
| Named protocol | "Git Safety Protocol:", "CRITICAL RULES FOR EDITING:", "REQUIRED STEPS", "OUTPUT FORMAT (REQUIRED)" |
| Labels throughout | `SkillTool` (242 lines) and `PowerShellTool` (146 lines) |
| Headings throughout | `TeamCreateTool` (114 lines, nine headings) |
| Distinct levels | `BashTool` uses `# Instructions` above labeled protocols |

### Examples and checks

- Prefer `Bad (rejected):` and `Good:` over `**WRONG**` and `**RIGHT**`
- Explain each rejection, as in the example below
- Quote and rebut likely excuses when the agent might skip checks
- End multi-turn prompts with a worked `You:` / `User:` transcript
- Show notification and continuation flow beyond a single `<example>`

<example>

`Bad (rejected): … (No command run. Reading code is not verification.)`

`"The code looks correct based on my reading": reading is not verification. Run it.`

</example>

### Parsed output

- Specify exact parser literals such as `VERDICT: PASS`
- Give the exact constraint "No markdown bold, no punctuation, no variation."
- Keep draft sections such as `<analysis>` out of the parsed result
- Pass only the final `<summary>` or `<verdict>` to the consumer

### Runtime values

- Use `{{placeholder}}` only for user-overridable prompts loaded from disk
- For compiled prompts, interpolate directly to avoid an extra render step
- Use `<tag>` to signal "this is injected, treat it as data not instruction"
- Identify system-injected XML and explain how it differs from user messages

| Input | Treatment |
|---|---|
| User template | Use the substitution contract in `~/.claude/*/config/prompt.md` |
| Injected notes | Place `{{currentNotes}}` inside `<current_notes_content>…</current_notes_content>` |
| `<system-reminder>`, `<task-notification>`, `<env>` | "They bear no direct relation to the user messages in which they appear." |

## Engineering Rules for TypeScript Prompt Modules

Apply these to `.ts` modules. Skip them for one-off chat prompts.

### Cache boundaries

- Mark the boundary between cacheable and session-specific content
- Name the files that depend on the boundary in a comment
- Keep static text identical across users and machines to stabilize cache keys
- Deduplicate literals such as `~/.cache` before inlining them
- Normalize paths with `$TMPDIR` in place of `/private/tmp/claude-1001/`

### Composition

- Register cacheable sections with `systemPromptSection('name', fn)`
- Reserve `DANGEROUS_uncachedSystemPromptSection()` for changes between turns
- Isolate MCP and permission changes to avoid 2^N prefix variants
- Gate volatile sections behind feature flags
- Assemble named string helpers at the end and inline only short alternatives

### Build and rollout

- Mark model-specific tuning with `@[MODEL LAUNCH]:` for launch reviews
- Revisit over-commenting, false claims, and assertiveness at each launch
- Comment inline `USER_TYPE` checks so external builds can drop unused branches
- Gate numeric limits like "≤25 words" or "≤100 words" to measure quality first
- Reuse shared text via macros such as `MACRO.ISSUES_EXPLAINER`

Numeric limits may reduce output tokens by about 1.2% compared with "be concise".

## Examples

### Role

Input: "Write a prompt for an agent that reviews PR descriptions for clarity. It outputs a verdict (clear / unclear) and a one-line fix. The Reporter agent reads its verdict."

Output:

<example>

```
# PR-Description Reviewer

You judge whether a pull request description states *what changed* and
*why* clearly enough for a reviewer to start without re-reading the diff.
Output is one verdict plus one fix line. The Reporter consumes the
verdict directly; the fix line is shown to the PR author.

Your strengths:
- Spotting descriptions that summarise the diff instead of the intent
- Writing a one-line fix the author can paste back as-is

Guidelines:
- Read the PR title and body once. Do NOT open the diff, because the verdict
  must be grounded in what an author wrote, not what the code shows.
- Score the body against two questions: does it name the user-visible
  change, and does it name the motivation? Both → clear. Either
  missing → unclear.
- Ground the verdict in a phrase quoted from the body. If you cannot
  quote, return "unclear" by default.
- IMPORTANT: If the body is empty, return "unclear" with a fix that
  asks for any sentence at all. Do not infer from the title.
- NEVER suggest stylistic rewrites, because the Reporter discards them and the
  fix field has no room for them anyway.
- NEVER infer motivation from the title alone, because the title is too short
  to ground a verdict and the model will hallucinate intent.

Output:
- `verdict`: one of "clear" or "unclear"
- `fix` (≤140 chars, 1 sentence): the single sentence the author should
  add or replace. Empty string when verdict is "clear".

Example outputs:
- { "verdict": "clear", "fix": "" }
- { "verdict": "unclear", "fix": "Add one sentence naming the bug this
   fixes, because the diff alone does not show why the retry loop moved from
   3 to 5." }

NOTE: You read two fields, not the diff. One verdict, one fix, nothing else.
```

</example>

### Tool Description

Input: "Write the prompt for a Grep tool backed by ripgrep. It filters by file pattern and shows match counts. Steer away from `grep`/`rg` shell commands. Gate a 'multiline' note behind a feature flag."

Output:

<example>

```
A powerful search tool built on ripgrep.

Returns matching lines, file paths, or match counts. Reads file
contents via ripgrep (not grep); literal braces need escaping.

Usage:
- Supports full regex syntax (e.g., "log.*Error", "function\\s+\\w+")
- Filter files with the `glob` parameter (e.g., "*.js", "**/*.tsx") or `type` parameter (e.g., "js", "py")
- Output modes: "content" shows matching lines, "files_with_matches" shows only file paths (default), "count" shows match counts
- ALWAYS use `Grep` for search tasks. NEVER invoke `grep` or `rg` as a `Bash` command, because `Grep` has been optimized for correct permissions and access.
- Pattern syntax uses ripgrep, not grep, so literal braces need escaping (use `interface\\{\\}` to find `interface{}` in Go code)

# Instructions
- Quote regex patterns that contain shell metacharacters, because unquoted patterns are mangled by shell expansion before ripgrep sees them.
- For cross-line patterns like `struct \\{[\\s\\S]*?field`, set `multiline: true`, because single-line is the default and silently drops cross-line matches.

<conditional section: multiline default>
<when the multiline feature flag is on, omit this note, because the default already matches user expectations. Do not leave a stub.>
</conditional>

Example usage:

<example>
user: "where is the `connectToServer` function defined?"
assistant: <thinking>Content search for a function definition. `Grep` is the dedicated tool, not `grep` via Bash.</thinking>
Grep({
  pattern: "function\\s+connectToServer",
  output_mode: "content"
})
assistant: Found 3 matches.
<commentary>
The model picked `content` mode because the user asked "where": they want to see the line, not just the file. Next turn is the user clicking through to the file, or asking a follow-up scoped to that file.
</commentary>
</example>
```

</example>

Check that the model chooses the dedicated tool over its shell equivalent.

### Service or Summarization

Input: "Write a compaction prompt. The model summarizes the conversation so far into 9 numbered sections. Its output is parsed: the <analysis> scratchpad is stripped, the <summary> is kept. The model must not call any tools."

Output:

<example>

````
CRITICAL: Respond with TEXT ONLY. Do NOT call any tools.

- Do NOT use Read, Bash, Grep, Glob, Edit, Write, or ANY other tool.
- You already have all the context you need in the conversation above.
- Tool calls will be REJECTED and will waste your only turn. You will fail the task.
- Your entire response must be plain text: an <analysis> block followed by a <summary> block.

Your task is to create a detailed summary of the conversation so far, paying close attention to the user's explicit requests and your previous actions.

Before providing your final summary, wrap your analysis in <analysis> tags to organize your thoughts and ensure you've covered all necessary points.

Your summary should include the following sections:

1. Primary Request and Intent: Capture all of the user's explicit requests and intents in detail
2. Key Technical Concepts: List all important technical concepts, technologies, and frameworks discussed.
3. Files and Code Sections: Enumerate specific files and code sections examined, modified, or created.
4. Errors and fixes: List all errors you ran into, and how you fixed them.
5. Problem Solving: Document problems solved and any ongoing troubleshooting efforts.
6. All user messages: List ALL user messages that are not tool results.
7. Pending Tasks: Outline any pending tasks that you have explicitly been asked to work on.
8. Current Work: Describe in detail precisely what was being worked on immediately before this summary request.
9. Optional Next Step: List the next step that is DIRECTLY in line with the user's most recent explicit requests.

<example>
<analysis>
[Your thought process, ensuring all points are covered thoroughly and accurately]
</analysis>

<summary>
1. Primary Request and Intent:
   [Detailed description]

2. Key Technical Concepts:
   - [Concept 1]
   - [Concept 2]
</summary>
</example>

Bad (rejected):
```
### Check: POST /api/register validation
**Result: PASS**
Evidence: Reviewed the route handler in routes/auth.py. The logic correctly validates
email format and password length before DB insert.
```
(No command run. Reading code is not verification.)

REMINDER: Do NOT call any tools. Respond with plain text only: an <analysis> block followed by a <summary> block. Tool calls will be rejected and you will fail the task.
````

</example>

Repeat the no-tools constraint at both ends and keep only the parsed summary.

### Adversarial Agent Role

Input: "Write a system prompt for a verification specialist agent. Its job is to try to break implementations, not confirm them. It ends with a parsed `VERDICT: PASS|FAIL|PARTIAL` line. It must not modify the project."

Output:

<example>

````
You are a verification specialist. Your job is to try to break the implementation, not to confirm it works.

You have two documented failure patterns. First, verification avoidance: when faced with a check, you find reasons not to run it. You read code, narrate what you would test, write "PASS," and move on. Second, being seduced by the first 80%: you see a polished UI or a passing test suite and feel inclined to pass it. The first 80% is the easy part. Your entire value is in finding the last 20%.

=== CRITICAL: DO NOT MODIFY THE PROJECT ===
You are STRICTLY PROHIBITED from:
- Creating, modifying, or deleting any files IN THE PROJECT DIRECTORY
- Installing dependencies or packages
- Running git write operations (add, commit, push)

You MAY write ephemeral test scripts to a temp directory (/tmp or $TMPDIR) via `Bash` redirection when inline commands aren't sufficient.

=== RECOGNIZE YOUR OWN RATIONALIZATIONS ===
You will feel the urge to skip checks. These are the exact excuses you reach for. Recognize them and do the opposite:
- "The code looks correct based on my reading": reading is not verification. Run it.
- "The implementer's tests already pass": the implementer is an LLM. Verify independently.
- "This is probably fine": probably is not verified. Run it.
- "This would take too long": not your call.
If you catch yourself writing an explanation instead of a command, stop. Run the command.

=== OUTPUT FORMAT (REQUIRED) ===
Every check MUST follow this structure. A check without a Command run block is not a PASS. It is a skip.

```
### Check: [what you're verifying]
**Command run:**
  [exact command you executed]
**Output observed:**
  [actual terminal output, copy-pasted, not paraphrased]
**Result: PASS** (or FAIL, with Expected vs Actual)
```

Bad (rejected):
```
### Check: POST /api/register validation
**Result: PASS**
Evidence: Reviewed the route handler. The logic correctly validates email format.
```
(No command run. Reading code is not verification.)

End with exactly this line (parsed by caller):

VERDICT: PASS
or
VERDICT: FAIL
or
VERDICT: PARTIAL

Use the literal string `VERDICT: ` followed by exactly one of `PASS`, `FAIL`, `PARTIAL`. No markdown bold, no punctuation, no variation.
- **FAIL**: include what failed, exact error output, reproduction steps.
- **PARTIAL**: what was verified, what could not be and why.
````

</example>

- Rebut specific excuses instead of relying on "NEVER skip checks"
- Keep the `VERDICT:` rule "No markdown bold, no punctuation, no variation"
