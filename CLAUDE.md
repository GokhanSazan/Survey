# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Overview

**Survey** is a currently empty repository owned by [GokhanSazan](https://github.com/GokhanSazan). The repository was initialized in January 2021 and contains only a placeholder `README.md`. No application code, framework, or tooling has been set up yet.

## Current State

```
Survey/
├── CLAUDE.md       ← this file
└── README.md       ← placeholder (contains only "# Survey")
```

## Git Workflow

- **Default branch**: `main` (remote), `master` (local alias)
- **Feature branches**: use the format `claude/<description>-<id>` for AI-assisted work
- Always commit with clear, descriptive messages
- Push to `origin/<branch-name>` with `-u` flag on first push

### Branch Setup

```bash
git checkout -b feature/<your-feature>
git push -u origin feature/<your-feature>
```

## Development Conventions (to be established)

Since the project has no code yet, the following are recommended defaults to adopt when the project is built out:

### General
- Keep files small and focused on a single responsibility
- Prefer editing existing files over creating new ones unless a new file is clearly warranted
- Do not add unnecessary comments — code should be self-explanatory

### Commit Messages
- Use imperative mood: "Add X", "Fix Y", "Remove Z"
- Keep the subject line under 72 characters
- Reference issues or PRs where relevant

### Security
- Never commit secrets, API keys, or credentials
- Use environment variables for all sensitive configuration
- Add a `.env.example` with placeholder values when introducing environment variables

## Adding a Tech Stack

When the project's tech stack is decided, update this file with:

1. **Setup instructions** — how to install dependencies and configure the environment
2. **Run commands** — how to start the dev server, build, and run tests
3. **Project structure** — description of each top-level directory
4. **Coding conventions** — language/framework-specific style rules
5. **CI/CD** — how pipelines are structured and what must pass before merging

## Notes for AI Assistants

- This repository is empty — do not assume any framework, language, or tooling is present
- Before implementing anything, confirm the intended tech stack with the user
- Do not create boilerplate files speculatively; wait for explicit direction
- Keep changes minimal and reversible until the project direction is established
