# CLAUDE.md

Guidance for AI assistants (Claude Code and others) working in this repository.

## Current state of the repository

> **This repository is currently a blank slate.** As of the last update to this
> file, the only tracked content is `README.md` (which holds the project title).
> There is no application code, no build system, no dependency manifest, and no
> test suite yet.

Because there is nothing to build or run yet, most of the sections below
describe **conventions to follow once code is added** rather than existing
workflows. **Keep this file updated**: the moment real structure lands (a
package manifest, a framework, a directory layout), revise the relevant
sections to match reality and remove this notice.

```
DomFontana99/
├── README.md      # Project title; expand with a real description as the project grows
└── CLAUDE.md      # This file — guidance for AI assistants
```

## How to keep this file useful

When you add meaningful structure to the project, update CLAUDE.md in the same
change. Specifically, document:

- **Stack & tooling** — language(s), framework(s), package manager, runtime
  versions. Pin them here so assistants don't guess.
- **Directory layout** — what lives where, and where new code of a given kind
  should go.
- **Commands** — the exact commands to install dependencies, run the app, run
  tests, lint, format, and build. Prefer copy-pasteable one-liners.
- **Conventions** — naming, formatting, error handling, and any patterns the
  codebase standardizes on. Point to representative files as examples.
- **Gotchas** — anything non-obvious that has bitten contributors before.

A good rule of thumb: if you had to discover something by reading the code or
trial-and-error, write it down here so the next assistant doesn't repeat the
work.

## Development workflow

### Branching

- The default/integration branch is `main`.
- **Do all work on a feature branch**, not directly on `main`. Create one if it
  doesn't exist before making changes.
- Never push to a branch other than the one you were asked to work on without
  explicit permission.

### Commits

- Write clear, descriptive commit messages in the imperative mood
  (e.g. "Add user authentication", not "Added" / "Adds").
- Keep commits focused; group related changes together.
- Commit and push only when the task warrants it or the user asks.

### Pull requests

- **Do not open a pull request unless the user explicitly asks for one.**

### Pushing

- Push with `git push -u origin <branch-name>`.
- On transient network failures, retry with exponential backoff
  (2s → 4s → 8s → 16s), up to 4 attempts.

## Conventions for assistants

- **Verify before claiming.** This repo has no tests or build yet, so there is
  nothing to lean on for confidence. Once tooling exists, run it and report real
  results — don't assert that something works without checking.
- **Match the surrounding code.** When code exists, mirror its style, naming,
  and patterns rather than importing conventions from elsewhere.
- **Don't invent structure that isn't there.** If a task needs a framework,
  directory, or dependency that doesn't exist, confirm the approach with the
  user before scaffolding it.
- **Keep the README and this file honest.** If the project's purpose becomes
  clear, fill in `README.md` accordingly and reflect it here.

## Open questions to resolve with the user

These are unknown today and will shape the conventions above. Confirm before
making assumptions:

- What is this project intended to be (web app, library, CLI, service, …)?
- Which language and framework should it use?
- Which package manager and tooling (linter, formatter, test runner) are
  preferred?
