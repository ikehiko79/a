# CLAUDE.md

This file provides guidance for AI assistants (like Claude) working in this repository.

## Repository Overview

This repository is currently in its initial state with no source code committed yet. Update this file as the codebase evolves.

**Repository:** `ikehiko79/a`
**Branch convention:** Feature branches follow the pattern `claude/<description>-<id>`

## Project Structure

_To be documented once source files are added._

```
/
├── CLAUDE.md       # This file
```

## Development Workflow

### Branching

- Default branch: `main` (or `master`)
- Feature branches: `claude/<feature-description>-<session-id>`
- Always develop on the designated feature branch, never directly on `main`

### Git Workflow

```bash
# Check current branch before starting
git branch

# Stage and commit changes
git add <specific-files>
git commit -m "descriptive commit message"

# Push to remote
git push -u origin <branch-name>
```

**Push rules:**
- Always use `git push -u origin <branch-name>`
- Branch names must start with `claude/` to avoid 403 errors
- On network failure, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

### Commit Messages

- Use imperative mood: "Add feature" not "Added feature"
- Keep subject line under 72 characters
- Reference issue numbers when applicable: `Fix login bug (#42)`

## Code Conventions

_To be documented once the language/framework is established._

### General Principles

- Prefer clarity over cleverness
- Keep functions small and single-purpose
- Write self-documenting code; add comments only where logic is non-obvious
- Avoid over-engineering — build only what is needed now

## Testing

_To be documented once a test framework is chosen._

### Running Tests

```bash
# Add test commands here
```

## Build & Run

_To be documented once build tooling is configured._

```bash
# Add build/run commands here
```

## Environment Setup

_To be documented once dependencies are established._

```bash
# Add setup steps here
```

## Key Conventions for AI Assistants

1. **Read before editing** — always read a file before modifying it
2. **Minimal changes** — only change what is directly requested or clearly necessary
3. **No speculative improvements** — do not refactor, add docstrings, or clean up code beyond the task scope
4. **Security first** — never introduce SQL injection, XSS, command injection, or other OWASP top-10 vulnerabilities
5. **Update this file** — when the project structure or conventions change, update CLAUDE.md to reflect the current state
6. **Branch discipline** — always verify you are on the correct feature branch before committing
7. **No force pushes to main** — destructive git operations require explicit user approval
