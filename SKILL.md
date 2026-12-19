---
name: git
description: "Bring local branches up to date with the remote. No argument: fast-forward local main to origin/main. With argument A: fetch origin/A, update local A, then rebase the current work branch a (if any) onto A (B>a → B>A>a). Stops and reports on conflicts or anything unexpected. Use only when the user calls it directly. /git [branch]"
argument-hint: "[branch (default: main)]"
disable-model-invocation: true
---

# git: sync with the remote branch

Target branch `T` = the branch written after the skill name (`main` if none). The remote is `origin`.
**Principle: if anything differs from what is expected at any step, stop there and report. Never resolve conflicts, stash, reset or push on your own.**

## Steps

1. **Check first**
   - Stop if `git status --porcelain --untracked-files=no` prints anything (tracked files have uncommitted changes). Ignore untracked new files (`??`). If one of them would be overwritten, git raises an error, so stop then.
   - Stop if a rebase or merge is in progress.
   - `C` = `git branch --show-current` (stop on a detached HEAD).
2. **Fetch**: `git fetch origin T`. Stop if it fails (no such branch, authentication and so on).
3. **Update local T**
   - If there is no local `T`: `git branch --track T origin/T`.
   - If there is, `git rev-list --left-right --count T...origin/T` → `only local / only remote`.
     - `0 0`: already the same.
     - `0 N` (remote is ahead): if `C == T`, `git merge --ff-only origin/T`; otherwise `git branch -f T origin/T`.
     - One or more commits only in local (local is ahead or the branches have diverged): **stop**. Show `git log --oneline origin/T..T` and report.
4. **Move the work branch on top** (only when an argument was given and `C != T`)
   - First show the commits that will move: `git log --oneline T..C`.
   - `git rebase T`.
   - On a conflict: note the conflicting files (`git diff --name-only --diff-filter=U`) → restore with `git rebase --abort` → stop and report.
   - If `C` has an upstream, only say "History has changed, so pushing needs `--force-with-lease`" (do not push).
   - When `main` was synced without an argument, do not rebase.

## Report

Three to five short lines in the user's language: target branch / commit before → after (short hashes) / whether a rebase was done and how many commits moved / if stopped, the reason and the choices for the user.
