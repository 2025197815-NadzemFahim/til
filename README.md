# TIL — Today I Learned

A growing collection of things I learn while studying and building in
**data, AI and computing**. One short note per lesson, written in my own words,
organised by topic.

**Author:** Muhammad Nadzem Fahim — Computer Science (Hons) student, UiTM Shah Alam

**Notes so far:** 2 · Full catalog: [index.md](index.md) · Activity: [log.md](log.md)

## Topics

| Topic | What's in it | Notes |
|-------|--------------|-------|
| [CUDA](cuda/) | GPU programming, kernels, memory, benchmarks | 0 |
| [SQL](sql/) | MySQL and Oracle queries, design, tuning | 0 |
| [Reinforcement Learning](reinforcement-learning/) | Q-learning, policy gradients, Gymnasium experiments | 0 |
| [Devtools](devtools/) | Editors, terminals, OS quirks, productivity tools | 1 |
| [Git](git/) | Git and GitHub workflows | 1 |

## Recent additions

- `2026-11-28` [First push is rejected if the GitHub repo was created with a README](git/first-push-rejected-when-github-repo-has-readme.md) - create the remote empty when you already have local commits.
- `2026-11-28` [Windows can't rename a folder that a terminal is using](devtools/windows-cant-rename-folder-open-in-terminal.md) - a terminal's working directory locks the folder; `cd ..` first.

## How it works

```
Quick capture (_inbox/) ──┐
Claude Code sessions ─────┼──► <topic>/ notes + labs ──► README + index + log updated
Coursework & reading ─────┘
```

- **Capture:** dump raw learnings into `_inbox/`, or tell Claude Code "capture this as a note".
- **Compile:** Claude files each note into the right topic folder, links related notes, and updates the README, topic READMEs, index and log.
- **Labs:** runnable code for bigger experiments lives in `<topic>/labs/`, linked from a note.
- **Lint:** periodic checks for broken links, orphan notes and outdated claims.

I decide what's worth learning and write the understanding; Claude handles the bookkeeping.

## Commands (typed to Claude Code in this repo)

| Command | What it does |
|---------|--------------|
| `capture this as a note: ...` | Turns something from the current session into a new note |
| `process inbox` | Refines raw captures in `_inbox/` into proper notes |
| `new topic: <name>` | Creates a new topic folder with its README |
| `new lab: <topic>/<name>` | Creates a runnable experiment in `<topic>/labs/` with a linked note |
| `answer from the notes: ...` | Answers a question using my notes, with links |
| `lint the notes` | Finds broken links, orphans and missing index entries |
