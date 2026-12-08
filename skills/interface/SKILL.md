---
name: interface
description: Format supplied or previously discussed interface proposals as compact, indented type outlines. Use when asked to present an existing interface design in this notation; preserve the design rather than inventing interfaces or alternatives.
---

# Interface

Format an existing interface proposal using the notation below.

## Input

Use the file or passage the user names. Otherwise, use the latest interface proposal in the conversation. If no proposal is available or the target is ambiguous, ask for the target.

## Format

- Put each type name on an unindented line.
- Indent fields two spaces and write them as `name: Type`.
- Mark optional fields with `?` before the colon: `name?: Type`.
- Write arrays as `Type[]`, unions with ` | `, and string literals in double quotes. Retain grouping when needed to preserve meaning, such as `(A | B)[]`.
- Put a union alias's members on one indented line beneath its name.
- Separate definitions with a blank line. Omit declaration keywords, enclosing braces, commas, and semicolons.

Preserve names, field order, types, optionality, and literal values. Leave referenced types undefined when their definitions were not supplied. Do not add fields, infer missing definitions, or propose alternatives. If the notation cannot express a supplied construct without losing meaning, ask for clarification instead of silently simplifying it.

## Output

Return one `text` code block containing the formatted proposal, without a preamble or explanation. Modify a file only when the user explicitly requests it; otherwise return the result in chat.

## Example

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
