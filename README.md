# git-sync

An AI coding skill that brings your local branches up to date with the remote before you start working. I always run it first, before developing.
The skill itself is named `git`.

## Why I made it

Starting work on top of old code makes later conflicts bigger.
This skill turns that everyday sync into one command, and stops whenever something is not as expected.

## Usage

| Input | What it does |
|---|---|
| `/git` | Bring local `main` up to `origin/main` |
| `/git develop` | Update local `develop`, then rebase the current work branch onto it |

## Safeguards

It stops and reports in the cases below. It never resolves conflicts, stashes, resets or pushes on its own.

- There are uncommitted changes.
- There are commits that exist only locally on the target branch.
- A conflict came up during the rebase. In that case it aborts the rebase and puts everything back.

## Installation (Windows PowerShell)

Claude Code:

```powershell
git clone https://github.com/cho-00/git-sync-skill.git "$HOME\.claude\skills\git"
```

Codex, Gemini CLI and VS Code Copilot (shared folder):

```powershell
git clone https://github.com/cho-00/git-sync-skill.git "$HOME\.agents\skills\git"
```

The folder must be named `git`. Some tools cannot load a skill whose folder name differs from its skill name.

## Using it with other AI tools

It follows [Agent Skills](https://agentskills.io/specification) (`SKILL.md`), an open format shared by several tools.

| Tool | How to call it |
|---|---|
| Claude Code, VS Code Copilot | `/git` |
| Codex | `$git` |
| Gemini CLI | Say "use the git skill" |

I use it with Claude. For the other tools I followed their official documentation but have not run it there myself.

See [SKILL.md](SKILL.md) for the exact steps.
