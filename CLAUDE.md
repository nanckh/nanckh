# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Status

This repository is currently **empty** — no source files, dependencies, or configuration exist yet. This CLAUDE.md serves as a foundation to be expanded once the project is established.

When the project is initialized, update all sections below with accurate information.

---

## Project Overview

> **TODO:** Describe what this project does, its purpose, and its target users.

---

## Tech Stack

> **TODO:** List the primary language(s), frameworks, and major libraries once chosen.

---

## Repository Structure

> **TODO:** Document the top-level directory layout once source code is added. Example:

```
/
├── src/          # Application source code
├── tests/        # Test files
├── docs/         # Documentation
├── scripts/      # Build/utility scripts
└── CLAUDE.md     # This file
```

---

## Development Setup

> **TODO:** Add setup instructions once the project is initialized.

Steps typically include:
1. Clone the repository
2. Install dependencies
3. Copy any environment config (e.g., `.env.example` → `.env`)
4. Run the project locally

---

## Common Commands

> **TODO:** Fill in the actual commands once the build system is chosen.

| Task | Command |
|------|---------|
| Install dependencies | `<command>` |
| Run development server | `<command>` |
| Run tests | `<command>` |
| Run linter | `<command>` |
| Build for production | `<command>` |

---

## Testing

> **TODO:** Describe the testing framework, how tests are organized, and how to run them.

- **Framework:** TBD
- **Location:** TBD
- **Naming convention:** TBD

---

## Code Style & Conventions

> **TODO:** Document code style rules, formatter configuration, and naming conventions once established.

Until a style guide is set, follow these general principles:
- Keep functions small and focused on a single responsibility
- Prefer explicit over implicit
- Write self-documenting code; add comments only where the logic is non-obvious
- Do not leave dead code, unused imports, or commented-out blocks

---

## Git Workflow

### Branching

- Feature branches should be named descriptively: `feature/<short-description>`, `fix/<short-description>`
- Claude Code branches follow the pattern: `claude/<task-description>-<session-id>`

### Commits

- Write commit messages in the imperative mood: "Add feature X", "Fix bug Y"
- Keep commits focused; avoid bundling unrelated changes
- Reference issue numbers where applicable: `Fix login redirect (#42)`

### Pull Requests

- Ensure all tests pass before opening a PR
- Include a clear description of what changed and why
- Keep PRs small and reviewable

---

## Environment Variables

> **TODO:** List required environment variables and their purpose once the project has configuration needs.

---

## AI Assistant Notes

These instructions apply specifically when Claude or another AI assistant is working in this repo:

1. **Read before modifying.** Always read a file before editing it. Never modify code you have not seen.
2. **Minimal changes.** Only change what is necessary to accomplish the task. Do not refactor, reformat, or "improve" unrelated code.
3. **No speculative additions.** Do not add error handling, logging, configuration options, or abstractions unless explicitly requested.
4. **Delete, don't comment out.** Remove unused code entirely rather than leaving it commented out.
5. **Test your changes.** Run the test suite after making changes and fix any failures before considering the task complete.
6. **Update this file.** When the project structure, commands, or conventions change, update the relevant sections of CLAUDE.md.
7. **Security.** Do not introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities. Validate input only at system boundaries.

---

## Keeping This File Current

This file should be updated whenever:
- The project is initialized with a tech stack
- New major dependencies are added
- Build, test, or lint commands change
- Directory structure changes significantly
- New conventions are adopted by the team
