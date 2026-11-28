---
title: Windows can't rename a folder that a terminal is using
date: 2026-11-28
topic: devtools
tags: [windows, powershell, filesystem]
source: own experiment
---

# Windows can't rename a folder that a terminal is using

**TL;DR:** If a PowerShell (or VS Code, Explorer) window has its current directory inside a folder, Windows locks it and renaming fails with "access denied" — `cd ..` out first.

## Context

I tried to rename my repo folder `C:\dev\data-ai-lab` while a PowerShell window was still `cd`'d into it. The rename failed with a permission error.

## What I learned

On Windows, a process's current working directory holds an open handle on that folder. Windows won't rename or delete a folder while something has a handle on it, so the error looks like a permissions problem even though it isn't. Linux and macOS don't have this restriction.

## Example

```powershell
cd C:\dev
Rename-Item data-ai-lab til
```

## Related

- [[first-push-rejected-when-github-repo-has-readme]]
