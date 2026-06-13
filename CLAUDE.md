# CLAUDE.md

This file documents the repository structure, conventions, and guidance for AI assistants working with this codebase.

## Repository Overview

**`ketanpatel2121/centralgit`** is a minimal Git learning and DevOps practice repository. It contains no application code — it exists to practice Git workflows, multi-author collaboration, and branch management.

## Repository Structure

```
centralgit/
├── juhu        # Text file: stores a Mumbai pincode (400049)
└── mumbai1     # Text file: practice commit messages from multiple contributors
```

### File Descriptions

| File | Content | Purpose |
|------|---------|---------|
| `juhu` | `pincode: 400049` | Practice file representing Mumbai locality data |
| `mumbai1` | Two lines of test text | Practice file modified by multiple contributors to simulate collaboration |

## Git History & Contributors

| Commit | Author | Date | Message |
|--------|--------|------|---------|
| `3d1e3cf` | ketanramani2121 | 2025-04-22 | `this is the first commit from mumbai` |
| `8e614c9` | shailesh | 2025-04-22 | `up` |

**Contributors:**
- **ketanramani2121** (`ketanramani21@gmail.com`) — primary author, Mumbai
- **shailesh** (`shailesh@gmail.com`) — collaborator

## Branches

| Branch | Description |
|--------|-------------|
| `master` | Main branch, production state |
| `claude/claude-md-docs-sp8zzi` | AI-assisted documentation branch |

## Technology Stack

- **No application code**, build tools, package managers, or frameworks
- Pure Git repository with plain text files
- No CI/CD pipelines, linters, or test suites

## Development Conventions

Since this is a learning repository, conventions are informal:

### Commit Messages
- Short, descriptive messages are preferred (current history uses very terse messages)
- No enforced format (no Conventional Commits, no issue references required)

### Branching
- `master` is the default/main branch
- Feature branches follow the pattern `<namespace>/<description>-<id>` (e.g., `claude/claude-md-docs-sp8zzi`)

### File Editing
- Files are plain text with no enforced formatting
- No linters, formatters, or pre-commit hooks are configured

## Working with This Repository

### For AI Assistants

1. **No build steps** — there is nothing to compile, install, or run
2. **No tests** — there is no test suite to execute
3. **No linting** — no code style enforcement tools are present
4. **Safe to edit text files directly** — changes to `juhu` and `mumbai1` are low-risk
5. **Always work on the designated branch** — do not push to `master` without explicit user instruction
6. **Commit and push** when asked to persist changes

### Common Tasks

| Task | How |
|------|-----|
| Add a new file | `Write` tool → create file → `git add` → `git commit` → `git push` |
| Edit existing file | `Edit` tool → `git add` → `git commit` → `git push` |
| Check current state | `git status`, `git log --oneline` |
| Switch branches | `git checkout <branch>` or `git switch <branch>` |

## Notes for Future Development

If this repository evolves into an actual application, the following should be added:
- A `README.md` with project purpose and setup instructions
- A `.gitignore` appropriate to the tech stack
- Dependency management files (e.g., `package.json`, `requirements.txt`)
- CI/CD configuration under `.github/workflows/`
- Update this `CLAUDE.md` to reflect the new structure
