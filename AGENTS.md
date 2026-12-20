# 3D Printing SolidCraft Skill (fork)

Agent-agnostic guidance for anyone (human or AI) working in this repository.

## Structure

- `skills/3d-print-designer/` — the Agent Skill (`SKILL.md` + reference files + `make-bambu-3mf.py`). This is what gets installed into `~/.claude/skills/` or `~/.agents/skills/`.
- `LICENSE` — MIT, upstream copyright (Wilson Waters, 2026) preserved per the terms of the fork.
- `README.md` — fork description, install, how it pairs with SolidCraft.
- `AGENTS.md` — this file.

## Working with the skill

The skill lives at `skills/3d-print-designer/`. Edit it directly; no build step is required for the standard Agent Skills format.

- `SKILL.md` is the entry point. Keep its YAML frontmatter valid (`name`, `description`). Every internal link must resolve to a file in the same directory.
- Reference files (`solidcraft-mcp-reference.md`, `printer-configuration.md`, `material-*.md`, `pattern-*.md`, `fdm-design-principles.md`, `printing-guidelines.md`, `printing-workflow.md`, `mechanical.md`, `bambu-3mf-export.md`) are loaded by the agent on demand per `SKILL.md`'s "load when" table.
- `make-bambu-3mf.py` is the Bambu Studio project 3MF packager. Python 3.8+ standard library only. No pip installs.

Before pushing changes to `SKILL.md` or a reference file:

1. `python3 -c "import yaml, sys; yaml.safe_load(open('skills/3d-print-designer/SKILL.md').read().split('---')[1])"` (or any other YAML lint) — frontmatter still parses.
2. `python3 -m py_compile skills/3d-print-designer/make-bambu-3mf.py` — no syntax errors.
3. `python3 skills/3d-print-designer/make-bambu-3mf.py --help` — argparse still loads.
4. `rg -n 'openscad|OpenSCAD|\.scad' skills/3d-print-designer/` — the remaining references are only in `make-bambu-3mf.py` (its legacy `--scad` flag and the optional OpenSCAD-based lib3mf round-trip verifier) and in prose that explicitly calls them out as legacy / optional. Anything else is an accidental leak.
5. `rg -n 'sonnet|fable|opus|claude-' skills/3d-print-designer/` — should return nothing. Claude model names belong in the repo README's attribution to the upstream project, not in the skill.

## Compatibility

The skill is written in the standard Agent Skills format (a directory containing `SKILL.md` with YAML frontmatter and markdown reference files). It installs into:

- `~/.claude/skills/<skill-name>/` for Claude Code
- `~/.agents/skills/<skill-name>/` for OpenClaw, OpenAI Codex and any other host that discovers Agent Skills from this common location

Do not add agent-specific hooks, plugin manifests, or model-specific sub-agent instructions. If a reviewer step is needed, describe what the reviewer *does* (render views, walk the checklist, return findings as `severity · what · where · suggested fix`) and let the host agent pick whichever reviewer model it has available.

## Commits, pull requests and attribution

Git and GitHub activity reads as the user's own work. Nothing in it should attribute the work to a specific AI assistant:

- **Commits:** the author and committer are the user, never an assistant. Set `git config user.name` and `user.email` to the user's identity (prefer a GitHub noreply address, which is public). Check with `git log -1 --format='%an <%ae> | %cn <%ce>'` before pushing.
- **Commit messages:** no `Co-Authored-By: Claude …` or similar trailers. No "Generated with X" lines.
- **Pull requests, reviews, comments:** no "Generated with X" footers, session links, or notes identifying the authoring assistant.

Naming the AI model that did a job is still fine when it records *what was used*, not who gets the credit (e.g. a note in `evals/` recording which model produced a run, or a file/folder name that includes the model id for disambiguation). This repository doesn't ship such records.

An "Unverified" badge on GitHub is expected.

## Upstream relationship

This is a fork of [`wilsonwaters/3d-printing`](https://github.com/wilsonwaters/3d-printing). The MIT LICENSE and upstream copyright are preserved. When pulling fixes from upstream, remember that the skill directory has moved from `.claude/skills/3d-print-designer/` to `skills/3d-print-designer/`, the plugin manifest in `.claude-plugin/` is gone, and the OpenSCAD-specific reference files, 3d-models and eval harness are not part of this fork.
