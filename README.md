# 3D Printing SolidCraft Skill

**Prompt → SolidCraft-measured, FDM-ready 3D print.**

A cross-agent Agent Skill that designs parametric, FDM-print-optimized 3D models on top of the [**SolidCraft MCP**](https://github.com/tangency-labs/solidcraft) CAD server — then runs a pre-declared measurement gate and packages a settings-baked Bambu Studio 3MF before hand-off.

Works out of the box in **Claude Code**, **OpenClaw**, and **OpenAI Codex** as a standard Agent Skill (`SKILL.md` + reference files).

> **This is a fork of [`wilsonwaters/3d-printing`](https://github.com/wilsonwaters/3d-printing)**, adapted from an OpenSCAD- and Claude-specific plugin into an agent-agnostic, SolidCraft-based QC skill. See [What changed in this fork](#what-changed-in-this-fork) for the full diff summary, and [LICENSE](LICENSE) for the upstream MIT copyright.

## What the skill does

Pairs with SolidCraft's own official skills (`solidcraft-modeling`, `solidcraft-checking`, `solidcraft-editing`) to provide the layer SolidCraft doesn't ship:

1. **Pre-build prompt dimensional-consistency audit.** Every dimension from the prompt is tabled (name / value / source) and stack-ups are closed (wall + clearance + component + clearance + wall = outer) before any CAD call. Hardware fit (heat-set inserts, fasteners, bearings) is matched to the real part's spec. Build volume is checked.
2. **Explicit, measurable dimensions.** Every dimension is a named parameter with a literal mm value. Derived values are one-line arithmetic of named parameters, with the resulting literal stated inline. No opaque formulas.
3. **Pre-declared check list + post-build measurement gate.** The checks are written *before* the build (`# | critical dimension | expected | tolerance | SolidCraft MCP tool`). After the build, every row is measured through SolidCraft (`measure`, `inspect_design`, `body_topology`, interference / clearance check), with `expected / measured / pass-fail` reported per row. Universal guards: one body per printed part, flat face on Z = 0, bounding box inside the build volume, every wall ≥ the material minimum. Screenshots are user courtesy only; they never count as checks.
4. **FDM engineering reference.** Printer specs (Bambu Lab P1S default: 0.4 mm nozzle, 256×256×256 mm build volume, 18×28 mm front-left exclusion), material rules for PLA / PETG / ABS / ASA / TPU 95A, support-free design patterns, tolerance / clearance tables, heat-set insert and fastener patterns, mechanical patterns (gears, snap-fits, hinges, bearings).
5. **Bambu 3MF packaging** via `make-bambu-3mf.py`: takes the STL (or geometry 3MF) that SolidCraft's `export` writes, wraps it in a Bambu Studio project 3MF with the user's named system presets bound and the model's overrides flagged. No manual settings entry in Bambu Studio — open and press Print.

## How it pairs with SolidCraft's official skills

| What | Owner | Why |
|---|---|---|
| CAD command syntax (`solidcraft-modeling`, `solidcraft-checking`, `solidcraft-editing`) | [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft) | Authoritative; upstream SolidCraft updates own this, so this fork never breaks when they ship a new release |
| FDM design rules (walls, overhangs, teardrop holes, EF compensation, orientation) | This skill | SolidCraft deliberately doesn't enforce DfM |
| Material rules (PLA / PETG / ABS / ASA / TPU: tolerances, shrinkage, wall minimums) | This skill | SolidCraft has no material model |
| Prompt dimensional-consistency audit | This skill | A human / agent discipline on top of the CAD |
| Pre-declared check list + measurement gate | This skill | SolidCraft's measurement tools answer questions; this skill decides which to ask |
| Bambu project 3MF packaging | This skill (`make-bambu-3mf.py`) | SolidCraft exports mesh/STEP, not a slicer project |

Load SolidCraft's own skills alongside this one — their descriptions trigger on CAD-building prompts, this skill's description triggers on 3D-printing / FDM / bracket / enclosure / STL / 3MF / Bambu / PLA / PETG / ABS / ASA / TPU prompts. Both load in parallel.

See [`skills/3d-print-designer/solidcraft-mcp-reference.md`](skills/3d-print-designer/solidcraft-mcp-reference.md) for the full MCP capability boundary.

## Install

The skill directory is a self-contained `SKILL.md` + reference files, in the standard Agent Skills format. Install by copying the skill directory into your agent's skills folder.

### Claude Code (CLI, VS Code, JetBrains)

```bash
git clone https://github.com/drvillo/3d-printing-solidcraft-skill.git
cp -r 3d-printing-solidcraft-skill/skills/3d-print-designer ~/.claude/skills/
```

### OpenClaw / OpenAI Codex / any Agent-Skills-compatible host

```bash
git clone https://github.com/drvillo/3d-printing-solidcraft-skill.git
mkdir -p ~/.agents/skills
cp -r 3d-printing-solidcraft-skill/skills/3d-print-designer ~/.agents/skills/
```

### Prerequisite: SolidCraft MCP server

The skill calls SolidCraft's MCP server for every CAD and measurement operation. Install from <https://github.com/tangency-labs/solidcraft>, then either:

```bash
# Headless (CI, scripted design)
solidcraft-cli mcp

# or GUI-attached (live interactive design)
solidcraft --control 7878
solidcraft-cli mcp --connect 127.0.0.1:7878
```

Register that MCP server with your agent (per-host MCP config). Load SolidCraft's own `solidcraft-modeling` / `solidcraft-checking` / `solidcraft-editing` skills too — they own the CAD command syntax.

### Optional: `make-bambu-3mf.py`

Python 3.8+ with the standard library. No pip installs. Bambu Studio is **not required** on the design machine — `make-bambu-3mf.py` carries the identity of every official Bambu printer preset.

## How it works

1. **The user describes the part** — one sentence is enough, more detail is better.
2. **The skill asks which printer** if it isn't named (defaults to Bambu Lab P1S: 0.4 mm nozzle, 256×256×256 mm). Specs for 20+ machines are built in (Bambu Lab X1C / P1S / P1P / A1 / A1 Mini, Prusa MK4S / MK3S+ / XL / Core One, Creality K1 / Ender 3, Voron 2.4 / Trident / 0.2, Elegoo, Ankermake, Ratrig).
3. **The skill picks a material** — PLA, PETG, ABS, ASA or TPU 95A, filtered by what the printer can actually run, and loads only that material's reference file.
4. **Prompt dimensional audit.** Before any CAD call, every dimension from the prompt is tabled, stack-ups are closed, hardware is matched, build volume is checked. Conflicts and missing fit-critical dimensions stop the build and surface as questions.
5. **The skill writes the check list** — critical dimensions, expected values, tolerances, and the SolidCraft MCP tool that measures each.
6. **The skill designs in SolidCraft** — using `solidcraft-modeling` / `solidcraft-editing` for the CAD syntax, modelling every part in print orientation on Z = 0, with explicit named parameters at literal mm values.
7. **Export the deliverables** — SolidCraft's `export` writes STL / 3MF / STEP. On a Bambu Lab printer, `make-bambu-3mf.py --mesh <stl>` wraps the mesh in a settings-baked Bambu Studio project 3MF.
8. **Post-build measurement gate** — every row of the pre-declared check list is measured through SolidCraft; universal guards (one body, flat Z = 0 face, bounding box, min wall) are checked; `clash_*` pairs must report empty overlap. Nothing is declared done while any row fails.
9. **Design review** — a fresh-eyes pass over the geometry via SolidCraft `screenshot` renders, triaging qualitative issues and verifying shape, mechanism and FDM-rule compliance. Any reviewer model the host agent provides works; no hard-coded sub-agent model.

## Printer support

| Brand | Models |
|---|---|
| **Bambu Lab** (default: P1S) | X1 Carbon / X1C, P1S, P1P, A1, A1 Mini |
| **Prusa** | MK4S / MK4, MK3S+ / MK3S, XL (single & multi-tool), Core One |
| **Creality** | K1C, K1 / K1 Max, Ender 3 V3 / V3 SE / V3 KE, Ender 3 / Pro / V2 |
| **Voron** | 2.4, Trident, 0.2 |
| **Elegoo** | Neptune 4 / 4 Pro |
| **Ankermake** | M5 / M5C |
| **Ratrig** | V-Core 4 |

Each entry carries build volume, nozzle sizes, max hotend and bed temps, enclosure, extruder type, multi-material and material caveats. Anything not listed falls back to a short spec questionnaire.

## Bambu 3MF export — open and press Print

For Bambu Lab printers the skill generates a Bambu Studio *project* `.3mf` from the STL that SolidCraft exports. A plain STL or geometry-only 3MF drops onto the plate with slicer defaults; a project 3MF carries the configuration with it, so layer height, wall count, infill, infill pattern and supports come back exactly as the model was designed for.

It's built by the bundled `make-bambu-3mf.py` (Python 3.8+, standard library only — no pip installs) and binds the user's own installed Bambu system presets by name, so there's no "customized preset" G-code warning. Filament stays the user's choice unless they ask for it to be baked in too. It works without Bambu Studio installed (it carries the identity of every official Bambu printer preset), and it self-verifies the written 3MF through lib3mf.

This is Bambu Studio / OrcaSlicer specific — PrusaSlicer, Cura and others don't read the settings-in-3MF format, so for those the skill hands off an STL plus the print settings from the design notes for manual entry.

## What changed in this fork

Adapted from upstream `wilsonwaters/3d-printing`:

**Kept**
- MIT LICENSE + upstream copyright (Wilson Waters, 2026).
- End-to-end design workflow scaffolding (requirements → design → build → verify → export / slice).
- FDM engineering reference docs: printer configuration (Bambu Lab P1S, 0.4 mm nozzle, 256×256×256 mm cleanly supported), FDM design rules, tolerance / clearance guidance, structural / fastener / heat-set insert guidance.
- Material references for PLA, PETG, ABS (OpenSCAD-specific snippets stripped; engineering content preserved).
- `make-bambu-3mf.py` and its `--mesh` entry point (now the default path, consuming SolidCraft STL / 3MF exports).

**Stripped**
- OpenSCAD-specific reference docs (`openscad-reference.md`), CLI calls, `.scad` templates, OpenSCAD-only verification scripts (`verify-model.py`, `verification.md`).
- Claude-specific model names (`sonnet`, `fable`, `opus`), Claude-only sub-agent review patterns, the pattern-proposal issue draft flow, and the Claude Code plugin manifest.
- The OpenSCAD-based eval harness (`evals/`), the OpenSCAD design example projects (`3d-models/`, preserved in git history), and the framework adapter outputs (`adapters/`, which are a Claude Code → other-framework artifact; the standard Agent Skills format now works directly across agents).

**Added**
- [`solidcraft-mcp-reference.md`](skills/3d-print-designer/solidcraft-mcp-reference.md): how to start SolidCraft's MCP (headless and GUI-attached modes), which MCP capabilities this skill uses (`measure`, `inspect_design`, `body_topology`, interference / clearance check, `screenshot`, STL / 3MF / STEP export), and the explicit boundary of what SolidCraft **does not** do (no FDM DfM, no material rules, no prompt audit, no Bambu packaging) — which is why this skill exists. Also makes clear that SolidCraft's own official skills remain the authoritative source of truth for CAD command syntax.
- [`material-tpu.md`](skills/3d-print-designer/material-tpu.md) and [`material-asa.md`](skills/3d-print-designer/material-asa.md): TPU 95A (bumpers, gaskets, feet, flex grips, interference-fit sleeves) and ASA (outdoor / UV / heat resistant parts), matching the depth and style of the existing PLA / PETG / ABS files.
- Core QC guardrails folded directly into `SKILL.md`: the pre-build prompt dimensional-consistency audit (Step 3), the explicit-named-literal-mm discipline, the pre-declared check table, and the post-build SolidCraft measurement gate.

See the pull request description for the full file-by-file change log.

## Repository layout

- [`skills/3d-print-designer/`](skills/3d-print-designer/) — the Agent Skill: `SKILL.md`, reference files, `make-bambu-3mf.py`.
- [`LICENSE`](LICENSE) — MIT, upstream copyright preserved.

## License

[MIT](LICENSE). Copyright © 2026 Wilson Waters (upstream); adapted in this fork.
