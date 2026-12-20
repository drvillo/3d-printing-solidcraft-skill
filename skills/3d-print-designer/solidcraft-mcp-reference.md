# SolidCraft MCP Reference

How this skill connects to **SolidCraft**'s Model Context Protocol (MCP) server to build, measure and export 3D-printable geometry, and the hard boundary of what SolidCraft does vs. what this skill adds.

## Prerequisite skills (load them alongside this one)

SolidCraft ships its own official skills that document the exact CAD command syntax:

- `solidcraft-modeling` — primitives, booleans, sketches, patterns, assemblies.
- `solidcraft-checking` — topology checks, repair, validation.
- `solidcraft-editing` — edits, feature history, body operations.

Source of truth: <https://github.com/tangency-labs/solidcraft>. Load whichever of those are needed for the CAD calls you make. **Upstream SolidCraft updates own the CAD syntax**; this skill does not mirror it, so SolidCraft releases don't break this fork.

This skill wraps those with the **FDM/QC layer** SolidCraft deliberately does not cover (see [What SolidCraft MCP does NOT do](#what-solidcraft-mcp-does-not-do) below).

## Starting the MCP server

The SolidCraft MCP server runs in one of two modes:

### Headless (CI, scripted design, no GUI)

```sh
solidcraft-cli mcp
```

Boots a kernel-only SolidCraft, speaks MCP on stdio, no window. Fastest, no rendering cost. Use this for scripted design turns, batch runs and CI gates.

### GUI-attached (live interactive design)

```sh
# Terminal A: start SolidCraft GUI with a control socket on 7878
solidcraft --control 7878

# Terminal B: the MCP server connects to that live GUI
solidcraft-cli mcp --connect 127.0.0.1:7878
```

The user sees every change in the SolidCraft window; the MCP client drives the same session. Use this when the user wants to watch the build, click around between CAD calls, or do manual edits in parallel.

The MCP server advertises the same tool set in both modes. If connection to `127.0.0.1:7878` fails, the GUI isn't listening — tell the user to start `solidcraft --control 7878` first.

## MCP capabilities this workflow uses

By workflow step (see `SKILL.md`):

### Build (Step 6)

Delegated to SolidCraft's own `solidcraft-modeling` and `solidcraft-editing` skills: primitives, booleans, sketches, patterns, fillets, chamfers, bodies, assemblies. This skill does not reimplement that syntax — read those skills for the exact calls.

### Inspection and measurement gate (Step 8)

- **`measure`** — distance between two picks (face-face, face-edge, point-point, axis-axis), radius/diameter of a cylindrical face or circular edge, angle between two faces/edges. One row of the pre-declared check table per `measure` call.
- **`inspect_design`** — report on a feature or body: dimensions, wall thickness, hole sizes, body list. Use for aggregate reports (e.g. "list every hole and its diameter").
- **`body_topology`** — vertex/edge/face/solid counts, body list, thin-wall scan, min feature size. Use to confirm "one body per printed part" and minimum wall ≥ material spec.
- **Interference / clearance check** (SolidCraft's `interference_check` or equivalent) — for every `clash_*` pair, report overlap volume (must be zero). Also reports clearance between non-overlapping bodies, so sliding-fit rows can read the gap directly.

### Courtesy view (optional)

- **`screenshot`** — isometric, top, front, right, section, assembled, exploded. For the user's visual review. **Never counts as a measurement.** Every `pass-fail` in the gate comes from the measurement tools above, not from pixels.

### Export (Step 7)

- **STL export** — one per printable body. Handed to the slicer, or to `make-bambu-3mf.py --mesh model.stl` for Bambu packaging.
- **3MF export** — geometry-only 3MF. Same hand-off path.
- **STEP export** — parametric interchange. Carried alongside the STL as the archival file for later edits in SolidCraft or any other CAD.

The geometry STL/3MF from SolidCraft **has no print settings**. For Bambu printers, `make-bambu-3mf.py --mesh <stl>` wraps the mesh in a project 3MF that opens in Bambu Studio with the user's named presets bound and the model's overrides flagged. See [bambu-3mf-export.md](bambu-3mf-export.md).

## What SolidCraft MCP does NOT do

SolidCraft is a CAD kernel with measurement and export. It deliberately stops short of the FDM-specific layer this skill supplies:

- **No FDM DfM enforcement.** SolidCraft happily models a 0.3 mm wall or a flat horizontal overhang; those don't print on an FDM machine. This skill enforces nozzle-multiple walls, 45° overhang limits, teardrop horizontal holes and bottom chamfers.
- **No material rules.** SolidCraft has no notion of PLA vs PETG vs ABS vs ASA vs TPU: tolerances, fit allowances, wall minimums, shrinkage compensation, enclosure/ventilation requirements. See the `material-*.md` files.
- **No printer rules.** SolidCraft doesn't know about the Bambu P1S's 18×28 mm front-left exclusion zone, nozzle-driven minimum feature sizes, or the X1/P1 stopper-clip mod. See [printer-configuration.md](printer-configuration.md).
- **No pre-build prompt dimensional-consistency audit.** SolidCraft will faithfully model whatever you ask, even if `wall + clearance + component + clearance + wall ≠ outer`. The audit (SKILL.md Step 3) is a human/agent discipline on top.
- **No pre-declared check list.** SolidCraft's measurement tools answer questions; they don't decide which questions matter. This skill declares the check table before the build so "done" is defined numerically.
- **No measurable-dimension discipline.** SolidCraft lets you stack opaque expressions. This skill requires every dimension to be a named literal with an inline mm value.
- **No Bambu project 3MF packaging.** SolidCraft exports mesh/STEP. Bambu Studio needs a project 3MF with presets bound, which is `make-bambu-3mf.py`'s job.

All of the above is why this skill exists, and why loading it alongside `solidcraft-modeling` / `solidcraft-checking` / `solidcraft-editing` gives a full prompt-to-print flow instead of a geometry-only one.

## Troubleshooting

- **No MCP tools available in your host agent.** Confirm the MCP server is running (`solidcraft-cli mcp` must still be in the foreground, or registered as an MCP server in your agent's config). Headless mode writes no files until you call `export`.
- **"Cannot connect to 127.0.0.1:7878".** GUI isn't listening. Start `solidcraft --control 7878` in the SolidCraft window first, then rerun `solidcraft-cli mcp --connect 127.0.0.1:7878`.
- **`measure` returns an unexpected value.** Check the picks: a `measure` on two parallel faces gives their perpendicular distance, not the model's overall dimension; a bounding box comes from `inspect_design`.
- **Interference check reports a tiny volume where parts "just touch".** Faces that only touch still look like overlap because of discretisation. Pose touching parts `FUDGE = 0.01 mm` apart in the `clash_*` body.
- **STL export silently writes nothing.** The active body selection may be empty; name the body explicitly in the export call.

## Keeping this skill in sync with upstream

This skill does **not** mirror SolidCraft's CAD command names, argument lists, or MCP payload schemas. Those live in SolidCraft's own `solidcraft-modeling` / `solidcraft-checking` / `solidcraft-editing` skills, which upstream owns. When SolidCraft renames a tool or changes a parameter, this skill still works: the FDM rules, the prompt audit, the check table, the material files and `make-bambu-3mf.py` are all independent of which exact MCP call draws the geometry.

The one place this skill names SolidCraft tools is the short capability list above (`measure`, `inspect_design`, `body_topology`, interference check, `screenshot`, STL/3MF/STEP export). These are high-level capabilities, not frozen tool names; if upstream splits or renames one, the measurement gate still describes what to do and the user's SolidCraft skills carry the current syntax.
