---
name: check
description: Run the pre-merge checks that the current change needs, in the background, and report the results. Use before merging to main or when asked to verify a change.
---

1. List the changed files: `git diff --name-only origin/main...HEAD` plus `git status --short`.
2. Read section 3 of `AGENTS.md` and pick every check those files can affect.
3. Run them as background tasks. Godot runs use `--headless`; open no windows.
4. Report each command with pass or fail, the failing output, and which checks were skipped and why.

Do not fix failures unless asked.
