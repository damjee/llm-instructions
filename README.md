# LLM Instructions

A collection of instruction documents for AI agents and language models.

## Skills

The LLM or harness selects independent skills by task and language:

- [Clean Code](./.agents/skills/clean-code/SKILL.md)
- [JavaScript Guidelines](./.agents/skills/javascript-guidelines/SKILL.md)
- [TypeScript Guidelines](./.agents/skills/typescript-guidelines/SKILL.md)
- [Python Guidelines](./.agents/skills/python-guidelines/SKILL.md)
- [Rust Guidelines](./.agents/skills/rust-guidelines/SKILL.md)
- [GDScript Guidelines](./.agents/skills/gdscript-guidelines/SKILL.md)
- [AAA Test Design](./.agents/skills/aaa-test-design/SKILL.md)
- [Behavioral Test Design](./.agents/skills/behavioral-test-design/SKILL.md)
- [README Writing](./.agents/skills/readme-writing/SKILL.md)
- [Issue Writing](./.agents/skills/issue-writing/SKILL.md)
- [Pull Request Writing](./.agents/skills/pr-writing/SKILL.md)

## Agents

- [AAA Test Reviewer](./.agents/agents/aaa-test-reviewer/agent.md) — review and grade tests against the AAA skill.

## Structure

### [guidelines/](./guidelines/)
Core guidance documents for code quality and testing. For the longer reference guides, start with [`guidelines/README.md`](./guidelines/README.md) and load only the files it recommends.

- **[README.md](./guidelines/README.md)** - Task router with minimal load recipes and file selection rules
- **[manifest.json](./guidelines/manifest.json)** - Machine-readable guide index with load and skip metadata
- **[clean-code-standards.md](./guidelines/clean-code-standards.md)** - Language-agnostic clean code principles
- **[testing-philosophy.md](./guidelines/testing-philosophy.md)** - Contract-driven testing philosophy
- **[languages/python/python-standards.md](./guidelines/languages/python/python-standards.md)** - Python-specific conventions and starter preferences
- **[languages/javascript/javascript-standards.md](./guidelines/languages/javascript/javascript-standards.md)** - JavaScript-specific conventions and starter preferences
- **[languages/typescript/typescript-standards.md](./guidelines/languages/typescript/typescript-standards.md)** - TypeScript-specific conventions and starter preferences
- **[languages/godot/gdscript-standards.md](./guidelines/languages/godot/gdscript-standards.md)** - Godot/GDScript-specific conventions and preferences

## Usage

These documents are designed to be:
- **Agent instructions** - Feed directly to AI coding assistants
- **Reference material** - For human developers
- **Prompt templates** - For code generation tasks
- **Style guides** - For team consistency

When using the longer reference guides, load [`guidelines/README.md`](./guidelines/README.md) first and follow its routing rules.

## Philosophy

All documents follow these principles:
- Clear, actionable instructions
- Formatted for AI consumption
- Based on practical experience
- Focused on quality without breaking functionality

