---
paths:
  - "godot/**"
  - "scripts/*.mjs"
  - "tools/**"
---

# Godot and Blender work

- Every Godot run uses `--headless`; every Blender run uses `--background`. See section 8 of `AGENTS.md`.
- A Godot run passes only with exit code 0 and no `SCRIPT ERROR`, `Parse Error` or `ERROR:` lines in its output.
- Balance numbers go in `godot/combat/data/balance_v1.json`, never in logic.
- Engine version is pinned in `.godot-version`. Setup: `docs/development/TOOLCHAIN.md`.
