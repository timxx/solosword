# AGENTS.md

## Don't Guess

Never implement a guess and ask for confirmation afterwards. If anything is ambiguous — requirements, scope, design trade-offs, or which of several approaches to take — stop before writing code and ask.

When you stop to ask:

- State the specific uncertainty and why it blocks progress.
- Offer concrete options, with a recommendation first and a one-line reason for it.

Ask once, with enough context to be answered in a single reply; don't drip-feed questions.

This applies to decisions, not to everything. Trivial, unambiguous changes — a typo, a formatting fix, a rename with no side effects — may proceed directly.

## OpenSpec workflow

This project runs development through OpenSpec (schema `superpowers-bridge`): risky changes go through a change folder, small fixes go straight to a PR.

**Open a change when**

- New feature / new capability, breaking change, architecture change, cross-system integration, DB schema change
- A verbal brainstorm is ready to land — scope fits in one sentence, major design forks decided, dependencies mapped (ready / mockable / unknown, one per dependency), acceptance criteria stateable, recent turns confirming instead of opening new forks. All five must hold, and the user must confirm: never open a change automatically.

**Skip the change (direct PR)**

- Bug fix that restores intended behavior without changing a contract, test backfill, lint / build config, non-breaking dependency upgrade, docs / typo, config value tweak

Principle: process ceremony scales with risk. External contracts / cross-system / compliance → change; everything else → direct PR.

**Running a change**

1. `openspec-ff-change` — generates every artifact in one pass (brainstorm, proposal, design, specs, tasks, plan). The pass does not license guesses: a question that changes an artifact gets asked while that artifact is being written, not decided silently and listed as an assumption at the end.
2. `openspec-apply-change` — worktree, then subagent-driven implementation (TDD and code review included)
3. `openspec-verify-change` — produces verify.md; failures go back to the owning artifact, then re-run
4. `openspec-continue-change` — produces retrospective.md, before the PR opens
5. `openspec-archive-change` — archive; the PR opens only after this

To review each artifact as it lands instead, use `openspec-new-change` then `openspec-continue-change` repeatedly.

Brainstorming and writing-plans output stays in `openspec/changes/<name>/` — never `docs/superpowers/specs/` or `docs/superpowers/plans/`.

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
