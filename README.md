# AI Capstone Project

Capstone repository for the AI-assisted development track — design, build, and document a full-stack application with Cursor as the primary development environment.

## Overview

This project follows a phased workflow: establish tooling and conventions first, then implement application features with AI-assisted coding, testing, and documentation. Stack details and assistant conventions live in [CLAUDE.md](CLAUDE.md).

## Tech Stack

| Layer | Choice |
|-------|--------|
| Runtime | Node.js (LTS) |
| Language | TypeScript |
| Package manager | npm |
| Version control | Git, [Conventional Commits](https://www.conventionalcommits.org/) |
| IDE / AI | [Cursor](https://cursor.com/) |

## Prerequisites

Install the following before cloning:

| Tool | Version | Purpose |
|------|---------|---------|
| [Node.js](https://nodejs.org/) | LTS (v22+) | Runtime and npm |
| [Git](https://git-scm.com/) | 2.x | Version control |
| [Cursor](https://cursor.com/) | Latest | IDE with AI assistant |

Verify your environment:

```bash
node --version
npm --version
git --version
```

## Getting Started

The repository is currently in the **Setup** phase. Application code and `package.json` will be added in later phases.

```bash
git clone https://github.com/<username>/<repo-name>.git
cd <repo-name>
```

Once `package.json` is present:

```bash
npm install
npm run dev   # when configured
npm test      # when configured
```

## Development Phases

| Phase | Focus | Status |
|-------|-------|--------|
| Setup | Toolchain, repo scaffolding, AI workflow | Complete |
| Build | Application code, tests, deployment | Planned |

## Project Structure

```
.
├── CLAUDE.md      # AI assistant context, stack, and coding conventions
├── README.md      # Project overview and setup
├── LICENSE        # MIT license
└── .gitignore     # Node.js ignore rules
```

## Conventions

- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) — see examples in [CLAUDE.md](CLAUDE.md)
- **AI workflow:** Read `CLAUDE.md` and this README before large changes; keep diffs focused
- **Secrets:** Never commit `.env` files, API keys, or tokens

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE).
