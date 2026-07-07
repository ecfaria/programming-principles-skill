# Programming Principles Skill

An OpenCode skill providing a canonical reference for programming principles and design patterns, optimized for AI agents and LLMs.

## Structure

- `rules/` - Individual rule files (one per principle)
  - `_sections.md` - Section metadata (titles, impacts, descriptions)
  - `_template.md` - Template for creating new rules
  - `generic-*.md` - Generic principles (KISS, YAGNI, DRY, etc.)
  - `relationships-*.md` - Inter-component principles (coupling, Law of Demeter, etc.)
  - `module-*.md` - Module/class design principles (SRP, OCP, LSP, etc.)
  - `testing-*.md` - Testing principles (FIRST, AAA)
- `SKILL.md` - Skill entry point (loaded by OpenCode)
- `AGENTS.md` - Compiled output with all principles expanded
- `metadata.json` - Document metadata

## Usage

This skill is automatically triggered when:
- Reviewing code quality or discussing architecture
- A principle name comes up (SOLID, KISS, DRY, YAGNI, SRP, etc.)
- Making design decisions about coupling, cohesion, inheritance, etc.
- Discussing testing patterns

## Adding a New Principle

1. Copy `rules/_template.md` to `rules/<section>-<name>.md`
2. Choose the appropriate section prefix:
   - `generic-` for Generic Principles (Section 1)
   - `relationships-` for Relationships Between Components (Section 2)
   - `module-` for Module & Class Design (Section 3)
   - `testing-` for Testing Principles (Section 4)
3. Fill in the frontmatter and content
4. Add the principle to `SKILL.md` quick reference and `AGENTS.md`

## Impact Levels

- `CRITICAL` - Foundational; violating causes systemic problems
- `HIGH` - Significant maintainability and design impact
- `MEDIUM` - Meaningful improvements to code quality
- `LOW` - Incremental or context-specific improvements

## Source

Originally sourced from [webpro/programming-principles](https://github.com/webpro/programming-principles) by Lars Kappert.
