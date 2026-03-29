# Claude Code Configuration

This repository is configured with Claude Code skills, agents, and rules.

## Structure

- `.claude/agents/` — 43 specialized agents (architect, code-reviewer, planner, etc.)
- `.claude/skills/` — 91 skills (pdf, xlsx, docx, tdd-workflow, frontend-patterns, etc.)
- `.claude/rules/common/` — Language-agnostic coding rules (style, testing, security, git workflow, patterns)

## Rules

Common rules in `.claude/rules/common/` apply to all work:
- `coding-style.md` — Code style and formatting standards
- `testing.md` — Testing practices and coverage
- `security.md` — Security best practices
- `git-workflow.md` — Git conventions
- `patterns.md` — Design patterns
- `performance.md` — Performance guidelines
- `hooks.md` — Hook configurations
- `agents.md` — Agent orchestration guide
- `development-workflow.md` — Development workflow
