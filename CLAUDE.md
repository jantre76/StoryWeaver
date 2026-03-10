# CLAUDE.md — StoryWeaver

This file provides guidance for AI assistants (Claude Code and similar tools) working in this repository.

---

## Project Overview

**StoryWeaver** is an AI-powered application scaffolded via Google AI Studio. The project is in its initial state — source code, dependencies, and application architecture have not yet been established beyond the repository setup.

- **Repository:** `jantre76/StoryWeaver`
- **Origin:** Google AI Studio (Gemini)
- **Current state:** Empty scaffold — only `README.md` exists

---

## Repository Structure

```
StoryWeaver/
├── README.md        # Project landing page (AI Studio banner)
└── CLAUDE.md        # This file
```

As the project grows, update this section to reflect the actual directory layout, e.g.:

```
StoryWeaver/
├── src/             # Application source code
├── tests/           # Test suite
├── docs/            # Documentation
├── .env.example     # Environment variable template
├── README.md
└── CLAUDE.md
```

---

## Git Workflow

### Branch Naming

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-assistant work: `claude/<session-id>`

### Commit Messages

Use concise, imperative commit messages:

```
Add story generation endpoint
Fix narrative context window overflow
Update README with setup instructions
```

Avoid vague messages like "fix stuff" or "update code".

### Push Protocol

Always push with upstream tracking:

```bash
git push -u origin <branch-name>
```

For AI-assistant branches, the branch must start with `claude/` and match the session ID.

---

## Development Workflow

Since the stack is not yet established, follow these steps when setting it up:

1. **Choose a stack** — document it in this file and `README.md`
2. **Initialize dependencies** — commit `package.json` / `requirements.txt` / equivalent
3. **Add `.gitignore`** — before committing any generated files
4. **Add `.env.example`** — document all required environment variables (never commit secrets)
5. **Write tests first** — establish a test runner before writing application code
6. **Update this file** — keep CLAUDE.md current as conventions solidify

---

## Environment Variables

No environment variables are currently defined. When they are added:

- Document every variable in `.env.example` with a comment explaining its purpose
- Never commit `.env` or any file containing real secrets
- Prefer explicit naming: `OPENAI_API_KEY`, `DATABASE_URL`, `PORT`, etc.

---

## Testing

No test framework is configured yet. When one is added, document:

- **How to run tests:** `npm test` / `pytest` / equivalent
- **How to run a single test:** the targeted command
- **Coverage requirements:** any minimum thresholds
- **Where tests live:** `tests/`, `__tests__/`, `*.test.ts`, etc.

---

## Code Conventions

Conventions will be established when source code is added. As a default:

- Prefer clarity over cleverness
- Keep functions small and single-purpose
- Document non-obvious logic with inline comments
- Follow the formatting rules enforced by the project's linter/formatter

---

## AI-Specific Notes

- This file should be updated whenever significant architectural decisions are made
- When adding new directories or patterns, add them to the structure section above
- Do not infer a technology stack — always read actual config/source files first
- When in doubt about conventions, check existing code before inventing new patterns
