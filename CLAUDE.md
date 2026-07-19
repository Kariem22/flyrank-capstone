# CLAUDE.md — Project Context for AI Assistants

Persistent context for Claude Code and Cursor when working in this capstone repository. Treat this file as the source of truth for stack choices and conventions.

## Project

AI-assisted capstone application for the AI-assisted development track. Scope and structure evolve by phase; read `README.md` for onboarding and this file before making substantive changes.

| Phase | Status |
|-------|--------|
| Setup | Complete |
| Build | Planned |

## Tech Stack

| Layer | Choice |
|-------|--------|
| Runtime | Node.js (LTS) |
| Language | TypeScript |
| Package manager | npm |
| Version control | Git, [Conventional Commits](https://www.conventionalcommits.org/) |
| IDE / AI | Cursor |

Application frameworks, databases, and deployment targets will be added during the Build phase and documented here when chosen.

## Coding Conventions

### TypeScript

- Prefer TypeScript over JavaScript for application code
- Use `async/await` instead of raw Promise chains
- Keep functions small and single-purpose
- Match existing naming, types, and patterns in a file before introducing new ones

### Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <description>
```

| Type | Use for |
|------|---------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `chore` | Tooling, dependencies, config |
| `refactor` | Code change without feature or fix |
| `test` | Tests only |

Examples: `feat(auth): add login endpoint`, `docs: update README setup steps`

### Security

- Do not commit secrets (`.env`, API keys, tokens, credentials)
- Use `.env.example` for required environment variable names when applicable

### AI workflow

- Read this file and `README.md` before large changes
- Minimize diff scope — only change what the task requires
- Run or suggest verification steps after substantive edits
- Propose Conventional Commit messages for each logical change

## Commands

```bash
npm install          # install dependencies (when package.json exists)
npm run dev          # start dev server (when configured)
npm test             # run tests (when configured)
git log --oneline    # review commit history
```

## Out of Scope (Unless Asked)

- Force-pushing to `main`
- Adding dependencies without stating why
- Large refactors unrelated to the current task
