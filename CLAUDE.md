# Instructions for Claude Code in this repo

This repo is a portfolio lab that future employers will read. Keep it clean and professional.

## Structure
- Every new project goes in its own folder: `experiments/<short-kebab-case-name>/`
- Each project folder must have:
  - `README.md` — problem, dataset (with source link), approach, results (numbers + a chart/screenshot), what I learned, how to run
  - `requirements.txt` for Python projects
  - code in `src/` or notebooks in `notebooks/`
- After adding a project, add a row to the Experiments table in the root `README.md`.
- If a project grows big, suggest moving it to its own repository.

## Code style
- Readable, expanded style: one statement per line.
- No one-line if/else, loops or functions — every block on its own lines.
- Clear variable names and short comments explaining the "why".

## Data
- Do not commit large datasets (> 50 MB) or private data. Put a download link/script in the README instead.
- Never commit secrets, API keys or `.env` files.

## Git
- Small, meaningful commits with clear messages (e.g. `Add EDA for diabetes dataset`).
- Explain to me what the code does so I can talk about it in interviews.
