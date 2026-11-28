# Instructions for Claude Code in this repo

This is my public "Today I Learned" (TIL) repo. Future employers will read it,
so keep it accurate, clean and professional. I think and curate; you do the bookkeeping.

## Layout
- Each topic is a top-level folder, lowercase kebab-case: `cuda/`, `sql/`, `reinforcement-learning/`, `devtools/`, `git/`.
  Create a new topic folder only when its first note needs it.
- `<topic>/<slug>.md` — one note per lesson.
- `<topic>/README.md` — one-line description of the topic, then a "Notes" list and a "Labs" list.
- `<topic>/labs/<name>/` — runnable code for bigger experiments (README.md, src/, requirements.txt).
  Every lab must have a note in the same topic that links to it.
- `_inbox/` — raw, unrefined captures waiting to be processed.
- `_templates/note.md` — the template every note follows (frontmatter + TL;DR + sections).
- `README.md` — intro, note count, Topics table (with a note count per topic), Recent additions (newest first, max 15), How it works, Commands.
- `index.md` — every note grouped by topic: `- [Title](path) - one-line takeaway`.
- `log.md` — newest-first log: `` `YYYY-MM-DD` **ingest|lint|reorg|lab** - what changed ``.

## Writing notes
- Slug = lowercase hyphenated version of a specific title (e.g. `cuda-thread-blocks-vs-grids`).
- Fill the template frontmatter: title, date (today), topic (the folder name), tags, source.
- The **TL;DR** line is mandatory and is copied into the READMEs and index.
- Write explanations in plain English as I would explain them. Keep notes short and focused on one idea.
- Link related notes with `[[slug]]` in the Related section, and add the backlink in the other note too.
- Do not invent facts. If unsure, say so in the note or ask me.
- Never paste large chunks of copyrighted text; summarise and link the source.

## After every change ("compile")
1. Update the topic's `README.md` (Notes / Labs lists).
2. Update the note counts, Topics table and Recent additions in the root `README.md`.
3. Update `index.md`.
4. Add a line to `log.md`.
5. Check that all `[[links]]` point to existing notes.

## Commands I'll use (intent matters, not exact wording)
- `capture this as a note: ...` — create a note from the current session.
- `process inbox` — turn each `_inbox/` file into a proper note, then delete the inbox file.
- `new topic: <name>` — create the topic folder + README and add it to the Topics table and index.
- `new lab: <topic>/<name>` — create a lab folder plus a linked note.
- `answer from the notes: ...` — answer using my notes and cite them with links.
- `lint the notes` — report broken links, orphan notes, notes missing from index, missing TL;DRs.

## Code style (labs and examples)
- Readable, expanded style: one statement per line.
- No one-line if/else, loops or functions — every block on its own lines.
- Clear variable names and short comments explaining the "why".

## Safety
- Never commit secrets, API keys, `.env` files or private data.
- No datasets > 50 MB; put a download link or script instead.

## Git
- One commit per note or logical change, message like `Add note: cuda thread blocks vs grids`.
- After writing code, explain it to me so I can talk about it in interviews.
