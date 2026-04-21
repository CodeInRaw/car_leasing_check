# Project Settings

## Purpose

This file stores project-specific operating instructions and stable context that should be reviewed before making changes.

## Required Startup Routine

1. Read `PROJECT_LOG.md` before starting work.
2. Review `README.md` for the public project description.
3. Inspect `git status` before editing anything.
4. Keep the project deployable as a static GitHub Pages site unless explicitly changed.

## Project Structure

- `index.html` — main application file with HTML, CSS, and JavaScript
- `README.md` — public project overview and usage notes
- `PROJECT_LOG.md` — progress history and current state
- `PROJECT_SETTINGS.md` — project instructions and non-sensitive configuration notes

## Technical Notes

- The app stores user-entered data locally in the browser via `localStorage`.
- The contract mileage limit is derived from:
  - annual mileage package
  - contract term
  - optional `+2,500 km` buffer
- The lease end date is derived from the chosen start date and contract term.
- GitHub Pages serves the site from the repository root on the `main` branch.

## Safety Rules

- Do not commit secrets, tokens, passwords, private API keys, or personal credentials.
- Do not place sensitive runtime data in tracked files.
- Keep any future machine-specific or secret-bearing files out of git.
- If local-only configuration is ever needed, store it in ignored files such as `.env`, `.env.local`, or `*.local`.

## Collaboration Notes

- Keep comments concise and focused on non-obvious logic.
- Prefer simple static-site-friendly changes over unnecessary tooling.
- Update `PROJECT_LOG.md` after meaningful project changes so the next session has current context.
