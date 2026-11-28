---
title: First push is rejected if the GitHub repo was created with a README
date: 2026-11-28
topic: git
tags: [git, github]
source: own experiment
---

# First push is rejected if the GitHub repo was created with a README

**TL;DR:** If you already have a local repo, create the GitHub repo completely empty (no README, .gitignore or license), or your first `git push` gets rejected.

## Context

Setting up this repo: I had a local commit already and was about to create the matching repo on github.com.

## What I learned

Ticking "Add README" / ".gitignore" / "license" on GitHub creates a commit on the remote. My local history and the remote history then have no common commit, so `git push` is rejected as non-fast-forward. Fix: create the remote empty, or `git pull --rebase origin main --allow-unrelated-histories` before pushing.

## Example

```powershell
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```

## Related

- [[windows-cant-rename-folder-open-in-terminal]]
