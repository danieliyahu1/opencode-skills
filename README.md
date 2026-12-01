# OpenCode Skills

My global [OpenCode](https://opencode.ai) skills — the reusable instruction sets that load on demand
when a task matches them.

Each top-level folder is one skill and follows the OpenCode convention: a `SKILL.md` with YAML
frontmatter (`name`, `description`) plus optional supporting files that the agent reads only when it
needs them.

## Install

Copy a skill (or all of them) into your global OpenCode skills directory:

```powershell
# Windows
Copy-Item -Recurse -Force .\* "$env:USERPROFILE\.config\opencode\skills\"
```

```bash
# macOS / Linux
cp -r ./* ~/.config/opencode/skills/
```

Project-scoped skills work the same way — drop the folder into `.opencode/skills/` inside a repo
instead. OpenCode discovers a skill from its `SKILL.md` frontmatter; the `description` is what the
agent matches against, so keep it specific.

## Skills

### Product and planning

| Skill | Use it when |
|---|---|
| [`prd`](./prd/SKILL.md) | You need a Product Requirements Document that acts as a complete contract — scope, functional and non-functional requirements, user flows, acceptance scenarios, decisions log |
| [`requirements-review`](./requirements-review/SKILL.md) | A PM hands you a requirements page and you need to surface gaps, ambiguities and missing edge cases before writing an HLD or code |
| [`hld`](./hld/SKILL.md) | A reviewed PRD needs to become a High-Level Design — components, behavior, dependencies, open questions |
| [`plane`](./plane/SKILL.md) | Work is tracked in Plane and you want consistent hierarchy, states, naming, dependencies and priorities |

### Code craft

| Skill | Use it when |
|---|---|
| [`clean-code`](./clean-code/SKILL.md) | Code works but needs to be *clean* — names, functions, comments, formatting, error handling, classes, smells and heuristics |
| [`uncle-bob-craft`](./uncle-bob-craft/SKILL.md) | Reviewing or writing code and architecture — Clean Architecture, The Clean Coder, Clean Agile, design-pattern discipline |
| [`test-writing`](./test-writing/SKILL.md) | Writing, planning or reviewing unit and integration tests |
| [`git-best-practice`](./git-best-practice/SKILL.md) | Making commits — one logical, independently revertable change per commit, with clean history before pushing |

### Decisions and communication

| Skill | Use it when |
|---|---|
| [`jobs-ive`](./jobs-ive/SKILL.md) | Simplifying a product, naming it, writing a tagline, cutting features, designing onboarding, or judging whether something is crafted or merely shipped |

## Adding a skill

```text
new-skill/
├── SKILL.md          # required: YAML frontmatter with name + description, then instructions
└── references/       # optional: deeper material loaded only when needed
```

Keep `SKILL.md` short and actionable; move long reference material into separate files so it is read
on demand instead of on every activation.
