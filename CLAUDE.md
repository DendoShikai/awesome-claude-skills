# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a documentation-only "awesome list" — a curated index of Claude Skills, resources, and tools. There is no build system, no test suite, and no source code. All work is editing `README.md` and `CONTRIBUTING.md`.

## Development Workflow

All changes go directly to `README.md`. No build step is needed. Verify changes with:

```bash
git diff README.md
```

PRs follow the format described in `CONTRIBUTING.md`: one item per PR with a descriptive title (e.g. `Add custom SQL query skill`).

## README Structure

`README.md` is organized into these top-level sections (in order):

1. **Official Skills** — Skills from `anthropics/skills`, grouped by category (Document, Design, Development, Communication, Skill Creation)
2. **Community Skills** — Collections/Libraries (with full detail blocks) then Individual Skills (a markdown table)
3. **Tools** — Utilities that work with skills (not skills themselves)
4. **Creating Your First Skill** — Collapsed `<details>` block with step-by-step guide
5. **Official Documentation & Resources** — Links to Anthropic docs
6. **Recent Updates** — Reverse-chronological changelog by month/date
7. **Skills vs Other Approaches** — Comparison tables
8. **Tutorials & Guides** — Written and video tutorials
9. **Articles & Blog Posts** — Published articles
10. **Security & Best Practices** — Collapsed `<details>` block
11. **Troubleshooting** — Collapsed `<details>` block with known issues and common problems
12. **FAQ** — Collapsed `<details>` block

## Formatting Conventions

**Skills and resources** use this format:
```markdown
- **[Name](link)** - Clear, concise description of what it does
```

**Individual community skills** are added as table rows:
```markdown
| **[skill-name](https://github.com/user/repo)** | Brief description |
```

**Collections** (like `obra/superpowers`) get a full bullet block with nested sub-bullets for notable commands/features and installation instructions.

## Content Acceptance Rules (from CONTRIBUTING.md)

- **Skill submissions require social proof**: skills need at least 10 GitHub stars or they will be closed automatically
- **No SaaS wrappers**: skills that solely call a specific commercial API or require a paid subscription are rejected
- **No AI-automated submissions**: PRs explicitly generated/submitted with AI assistance are closed without comment
- **Standalone value required**: content must not be a funnel to commercial products
- **One item per PR** unless items are closely related

## .gitignore Note

`CLAUDE.md` and `.claude/` are gitignored by default in this repository. To commit this file, use `git add -f CLAUDE.md`.
