# Agent practices

How AI agents work in this repository. The binding rules are in [`/AGENTS.md`](../../AGENTS.md); this page explains the setup.
Adapted on 2026-12-20 from [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) (commit `f903610`).

## Where instructions live

| File | Read by | Holds |
| --- | --- | --- |
| `AGENTS.md` | Every agent | Shared rules. Keep it under 200 lines |
| `CLAUDE.md` | Claude Code | Only the import of `AGENTS.md` |
| `.claude/rules/*.md` | Claude Code | Rules for some paths (`paths:` frontmatter), loaded when those files are touched |
| `.claude/skills/<name>/SKILL.md` | Claude Code | Repeated workflows, such as `/check` |
| `.claude/settings.json` | Claude Code | Rules the tool enforces itself |
| `CLAUDE.local.md`, `.claude/settings.local.json` | Claude Code | Personal, not committed |

A rule that every agent must follow goes in `AGENTS.md`: other agents may not read `.claude/`.
A rule that must always hold belongs in `.claude/settings.json` too where it can be expressed there, since written instructions can be missed.

## Habits

- **Plan first** for multi-file work, and split it into steps small enough to check one by one.
- **Verify** with the real command, not by reading the code. Report what you ran and what you did not.
- **Watch context.** Start a new session for unrelated work. In a long one, compact early and say what to keep.
- **Use subagents** when only the conclusion of a search or review is needed. A second agent reviewing a diff catches bugs the author misses.
- **Background terminal tasks** for anything long, so the logs stay readable and the owner's PC stays usable.
- **Small pull requests**, one piece of work each.
- **Turn repeats into skills** once a workflow has been typed more than a few times.

## What `.claude/settings.json` enforces

- Blocks force pushes, `git reset --hard` and `git clean`.
- Blocks reading private keys, `server.env` and `accounts.env`.
- Asks before any desktop (mouse, keyboard, screen) control.

The patterns match the start of a command, so they are a safety net, not a guarantee: the rules in `AGENTS.md` still apply.

## Deliberately not adopted

- The reference repository's broad `allow` list (every shell command and edit): permission choices stay with each user.
- Its sound hooks, spinner text and status line: they are cosmetic, and sounds would disturb.
- One commit per file: commit per coherent change instead.
