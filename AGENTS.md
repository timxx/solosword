# AGENTS.md

## Don't Guess

Never implement a guess and ask for confirmation afterwards. If anything is ambiguous — requirements, scope, design trade-offs, or which of several approaches to take — stop before writing code and ask.

When you stop to ask:

- State the specific uncertainty and why it blocks progress.
- Offer concrete options, with a recommendation first and a one-line reason for it.

Ask once, with enough context to be answered in a single reply; don't drip-feed questions.

This applies to decisions, not to everything. Trivial, unambiguous changes — a typo, a formatting fix, a rename with no side effects — may proceed directly.

## Commits

Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

- **Scope**: optional, a short noun for the affected area (e.g. `auth`, `cli`).
- **Description**: imperative mood, lowercase, no trailing period.
- **Breaking changes**: mark with `!` after the type/scope and/or a `BREAKING CHANGE:` footer.
- **Language**: commit messages must be written in English.
