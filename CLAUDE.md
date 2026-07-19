# CLAUDE.md — Project Context for AI Assistants

This file gives Claude Code / Cursor persistent context about this capstone repo.

## Project

AI-assisted capstone application. Stack and scope will evolve as phases progress; treat this file as the source of truth for conventions.

## Stack

| Layer        | Choice              |
|-------------|---------------------|
| Runtime     | Node.js (LTS)       |
| Language    | TypeScript          |
| Package mgr | npm                 |
| VCS         | Git, Conventional Commits |
| IDE / AI    | Cursor              |

## Conventions

### Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <description>

feat:     new feature
fix:      bug fix
docs:     documentation only
chore:    tooling, deps, config
refactor: code change, no feature/fix
test:     tests only
```

Examples: `feat(auth): add login endpoint`, `docs: update README setup steps`

### Code style

- Prefer TypeScript over JavaScript for application code
- Use `async/await` over raw Promise chains
- Keep functions small and single-purpose
- Match existing naming in the file before introducing new patterns
- Do not commit secrets (`.env`, API keys, tokens)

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

## Out of scope (unless asked)

- Force-pushing to `main`
- Adding dependencies without stating why
- Large refactors unrelated to the current task
