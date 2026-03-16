# CLAUDE.md

This file provides guidance for AI assistants (e.g., Claude Code) working in this repository.

---

## Project Overview

**Repository:** Rocket-Hack/Rocket-Hack
**Status:** Early-stage / bootstrapping

This repository is currently empty. This CLAUDE.md was created to establish conventions and workflows from the start so that AI assistants can contribute consistently as the project grows.

> Update this section with a project description, purpose, and tech stack once the codebase is initialized.

---

## Repository Structure

> This section should be updated to reflect the actual directory layout once files are added. A typical structure might look like:

```
/
├── CLAUDE.md          # This file
├── README.md          # Human-facing project overview
├── src/               # Source code
├── tests/             # Test suites
├── docs/              # Documentation
├── scripts/           # Build/automation scripts
└── ...
```

---

## Git Workflow

### Branch Naming
- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-generated branches: `claude/<task-description>-<session-id>`

### Commit Messages
- Use the imperative mood: "Add feature X", not "Added feature X"
- Keep the subject line under 72 characters
- Reference issue numbers where applicable: `Fix auth bug (#42)`

### Push Policy
- Never push directly to `main` without a pull request (unless the repo is in solo/early-stage mode and this policy has been explicitly relaxed)
- Always push with tracking: `git push -u origin <branch-name>`

---

## Development Setup

> Fill in this section once the project has a build system, dependencies, or runtime environment. Include:
> - Prerequisites (language runtime versions, tools)
> - Install steps (`npm install`, `pip install -r requirements.txt`, etc.)
> - Environment variable setup (`.env.example` reference)
> - How to run the project locally

---

## Testing

> Fill in this section once tests exist. Include:
> - How to run the full test suite
> - How to run a single test file
> - Coverage requirements or targets
> - Any test naming conventions

---

## Code Style & Conventions

> Fill in this section once a language/framework is chosen. Common things to document:
> - Linter and formatter in use (e.g., ESLint + Prettier, Black + isort, golangci-lint)
> - How to run the linter: `npm run lint`, `make lint`, etc.
> - Auto-formatting on save or pre-commit hooks
> - Naming conventions (files, functions, variables, classes)
> - Import ordering rules

---

## Key Files & Entry Points

> Once source code is added, document:
> - Main entry point(s)
> - Configuration files and what they control
> - Generated files that should not be edited manually

---

## AI Assistant Guidelines

### Do
- Read this file at the start of every session to understand current conventions
- Update this file when new conventions, tools, or workflows are established
- Keep commits small and focused on a single concern
- Prefer editing existing files over creating new ones unless a new file is clearly necessary
- Check for existing utilities/helpers before writing new ones

### Don't
- Push to `main` directly unless explicitly authorized
- Add dependencies without documenting them
- Leave TODO comments without associated tracking (link to an issue or explain inline)
- Over-engineer: implement only what the current task requires
- Add error handling, fallbacks, or abstractions for scenarios that don't yet exist

### When the Codebase is Unclear
- Use `Grep` and `Glob` to explore before making assumptions
- Read relevant source files before suggesting or making changes
- Ask for clarification rather than guessing at intent

---

## CI/CD

> Document CI/CD pipelines here once configured. Include:
> - What checks run on pull requests
> - Deployment targets and triggers
> - How to check pipeline status locally or via CLI (`gh run view`, etc.)

---

## Changelog

| Date       | Change                                      |
|------------|---------------------------------------------|
| 2026-03-16 | Initial CLAUDE.md created (empty repo)      |
