# Coding Standards

Centralized coding standards and refactoring approach, referenced from any repository.

## Reading order

Every session, before looking at the code:

1. **`refactor-guide.md`**, the *mode*: how to work collaboratively, when to push back, what earns its place.
2. **`philosophy.md`**, the *values*: the language-agnostic principles to internalize (the best code is no code, names, cohesion, comments, the philosophical foundations).
3. **`<language>/coding-standards.md`** and **`<language>/anti-patterns.md`**, the *patterns*: what good code looks like in that language, and what looks productive but hurts.
4. **The project's own context**: its `AGENTS.md` or `CLAUDE.md`, `README.md`, recent commits.

Without the guide, the standards become a mechanical checklist; with it, they become tools used with judgment.

## Judgment first

These standards are strong defaults, not absolute laws, applied with judgment, never mechanically. When a rule and clarity collide, the application is wrong, not the rule: find what an experienced engineer would naturally write that still honors the intent. Examples lean on one language for legibility; the principle is the point, so translate the syntax.

## The Two-Step Rule

These standards are the *target*; the codebase's existing patterns are the *starting point*. Before applying them:

1. **Learn the patterns already in place.** Read enough of the repo to understand its conventions. Some will be deliberate and worth preserving, even where they differ from these standards.
2. **Propagate the good. Replace the bad.** Deliberate conventions that aid readability, maintainability and evolution stay; accidental cruft and harmful patterns are replaced with what is here. Never propagate garbage just because it exists; never overwrite a deliberate choice just because the standard says otherwise.

A project convention that deliberately deviates from these standards is a decision worth surfacing, never silently overriding.

## Structure

```
coding-standards/
  refactor-guide.md      ← the mode: how to run a session
  philosophy.md          ← the values: language-agnostic principles + foundations
  <language>/
    coding-standards.md  ← positive rules: how to write code well
    anti-patterns.md     ← negative rules: what looks productive but hurts
```

A cross-cutting value lives once, in `philosophy.md` or `refactor-guide.md`, and the language files point to it rather than restating it. Each rule is stated in one place; the other file names it in a line. Anti-patterns are largely language-agnostic (YAGNI, cargo-culting, silent decisions), and each language's file appends its own section.

- `python/`: type hints (no `Any`), pydantic and dataclasses, asyncio, ruff.
- `typescript/`: Zod, Node.js async discipline, strict compiler usage.
