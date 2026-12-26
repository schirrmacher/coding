---
name: interface
description: Format supplied or previously discussed interface proposals as compact, indented type outlines. Use when asked to present an existing interface design in this notation; preserve the design rather than inventing interfaces or alternatives.
---

# Interface

Format an existing interface proposal as a compact type outline.

## Context

- Use the named file or passage, then the latest proposal in the conversation
- Ask for the target if the proposal is missing or ambiguous

## Notation Protocol

- Preserve names, field order, types, optionality, and literal values
- Leave referenced types undefined if their definitions were omitted
- Avoid new fields, inferred definitions, and alternative designs
- Ask for clarification if the notation would lose meaning

## Your task

1. **Lay out the definitions**
   - Put each type name on an unindented line
   - Separate definitions with a blank line
   - Omit declaration keywords, enclosing braces, commas, and semicolons
   - Put a union alias's members on one indented line beneath its name

2. **Format fields and types**
   - Indent fields two spaces and write them as `name: Type`
   - Mark optional fields with `?` before the colon as in `name?: Type`
   - Write arrays as `Type[]` and separate union members with ` | `
   - Preserve grouping where needed, as in `(A | B)[]`
   - Enclose string literals in double quotes

3. **Return the proposal**
   - Return one `text` code block in chat without a preamble or explanation
   - Modify a file only when the user explicitly requests it

## Example

<example>

```text
Request
  messages: Message[]
  tools?: ToolDefinition[]
  parameters: Parameters

ToolDefinition
  FunctionTool | CustomTool | ProviderTool

FunctionTool
  type: "function"
  name: string
  description?: string
  inputSchema: JSONSchema

CustomTool
  type: "custom"
  name: string
  description?: string
  inputFormat: "text" | Grammar

ProviderTool
  type: "provider"
  provider: string
  name: string
  configuration?: JSON

Grammar
  syntax: "lark" | "regex"
  definition: string
```

</example>
