# Dotfiles

Personal dotfiles and Claude Code skills. Run `make` to install.

```sh
make
```

Symlinks skills and gitignore, includes gitconfig. `user.email` stays local.
Skills land in `~/.claude/skills` and `~/.agents/skills` (Codex and OpenCode). The installer keeps
OpenCode from scanning the duplicate Claude links. Managed OpenCode command copies also land in
`~/.config/opencode/commands`, making every skill visible in the default `/` autocomplete.
Restart OpenCode after running `make` so it reloads the links.

## Claude Code Skills

| Skill | What it reviews |
|---|---|
| `/mature-dataflow` | Data flow between components, layers, and systems |
| `/mature-interfaces` | Types, API contracts, and module boundaries |
| `/mature-logic` | Separation of concerns, correctness, edge cases |
| `/mature-performance` | Efficiency, resource management, scalability |
| `/mature-testing` | Public API coverage, behavior-driven tests, naming |
| `/align` | Rewrite code, documentation, or other artifacts to match the style of their surroundings |
| `/format` | Turn any text into concise sections and bullets while preserving its meaning |
| `/humanize` | Walk through code or changes and explain which names, patterns, and abstractions help or hinder understanding |
| `/deepcopy` | Port a reference codebase into this project, tests-first |
| `/deepspec` | Implement a specification (RFC/standard) into this project, conformance-first |
| `/commit-name` | Generate a short commit message from current changes |
| `/chunk [n]` | Split unstaged changes into balanced, dependency-ordered commits with passing tests |
| `/mr`, `/pr` | Create pull or merge requests on GitHub or GitLab, with an optional approved chain |
| `/ask` | Clarify requirements one question at a time and produce an implementation-ready plan |
| `/p`, `/prop`, `/propose` | Present concrete design options for code APIs and architectures, or ranked naming candidates |
| `/interface` | Format existing interface proposals as compact, indented type outlines |
| `/mr-summary` | Generate a concise merge request summary with examples |
| `/handover` | Create a handover doc for another agent to pick up work |
| `/shorten` | Compress a file, pasted text, or prior context — drops what the reader can derive. Levels: `tight` (nothing lost), default, `core` |

## Git

Aliases, core settings, and a global gitignore. Set your email per machine:

```sh
git config --global user.email "you@company.com"
```
