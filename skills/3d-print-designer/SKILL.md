---
name: 3d-print-designer
description: 'Designs and QCs parametric, FDM-print-optimized 3D models using the SolidCraft MCP server. Reconciles prompt dimensions, enforces explicit measurable parameters, selects material (PLA/PETG/ABS/ASA/TPU), optimizes print orientation and layer adhesion, exports STL/3MF (and settings-baked Bambu 3MF), then runs a measurement gate through SolidCraft MCP. Triggers: "create a 3D model", "design a part", "make an STL/3MF", "design a bracket/enclosure/gear/mount", "SolidCraft", "printable", or mentions CAD, FDM, filament, Bambu, PLA/PETG/ABS/ASA/TPU, heat-set inserts, or printable assemblies.'
---

# 3D Print Designer (SolidCraft MCP edition)

Design and QC parametric, FDM-print-optimized 3D models with the **SolidCraft MCP server** doing the CAD and measurement work. This skill supplies the FDM engineering rules, the prompt-reconciliation and measurement gates, the material/tolerance guidance, and the Bambu 3MF packaging step — the parts SolidCraft's own skills do not cover.

**Load it alongside SolidCraft's own skills** (`solidcraft-modeling`, `solidcraft-checking`, `solidcraft-editing` from <https://github.com/tangency-labs/solidcraft>): those remain the source of truth for CAD command syntax. This skill wraps them with the FDM/QC layer.

## How to work

The expensive failure is writing CAD calls that encode a dimension error the prompt already contained. So:

- **Reconcile first, build second.** Do the prompt dimensional-consistency audit ([Step 3](#step-3-prompt-dimensional-consistency-audit)) before any CAD call. Never guess a fit-critical dimension.
- **Compute with tools, not in your head.** Fits, stack-ups, clearances and interference go through SolidCraft `measure` / `inspect_design` / interference-check tools, not through your reasoning. Record the number each tool returns.
- **One literal per dimension.** Every dimension is a named parameter with a literal mm value. Derived values are one-line arithmetic of named parameters with the resulting literal stated inline. No opaque formulas.
- **Pick, don't survey.** Take the simplest approach that meets the acceptance list, and mention alternatives in one line. Ambiguity is a question for the user, not for extended thought.
- **Read only what the step needs.** Each reference below says when to load it. Run the bundled `.py` tools; don't read their source (`--help` lists the options).

## Step 0: SolidCraft MCP server (always first)

If the SolidCraft MCP tools (`measure`, `inspect_design`, `body_topology`, interference/clearance check, `screenshot`, STL/3MF/STEP export) are not reachable, **your first reply is only how to start it**: no CAD calls, no design yet. Read [solidcraft-mcp-reference.md](solidcraft-mcp-reference.md) for the two supported modes (headless `solidcraft-cli mcp`, or GUI-attached `solidcraft --control 7878` + `solidcraft-cli mcp --connect 127.0.0.1:7878`), what each MCP capability does, and what SolidCraft deliberately does not do (FDM DfM, material/tolerance rules, prompt reconciliation, Bambu 3MF packaging — which is why this skill exists).

## Step 1: Printer

If the user has not named a printer (or given its build volume and nozzle), **ask only that question**: no design yet. Once you know it, read [printer-configuration.md](printer-configuration.md). It has the known-printer specs table (Bambu Lab P1S / X1C / P1P / A1 / A1 mini and others), the manual fallback, and how the specs drive the design.

**Default printer when the user says "something like a Bambu":** Bambu Lab P1S, 0.4 mm stainless nozzle, 256 × 256 × 256 mm build volume (actual printable square ≈ 220 mm because of the X1/P1 front-left cutter exclusion). Confirm before building.

When modifying an existing model, its headers already name the printer and material — see [Modifying an existing model](#modifying-an-existing-model).

## Step 2: Material

Pick within the printer's capabilities. Warn if the printer can't run the requested material and suggest an alternative. If the user hasn't specified one:

| Use Case | Recommended | Why |
|---|---|---|
| Prototypes, visual models, fine detail | **PLA** | Best overhangs, dimensional accuracy, easy to print |
| Functional/mechanical parts, snap-fits | **PETG** | Ductile, impact-resistant, excellent layer adhesion |
| Outdoor use, UV, moderate heat (up to ~80 C) | **ASA** | UV-stable, heat-tolerant; needs enclosure |
| Watertight containers, cold food contact | **PETG** | Low water absorption, food-safe grades (coated) |
| High heat resistance (up to 80 C), impact | **ABS** | Tg 100-110 C, 3-5x impact strength of PLA; needs enclosure + ventilation |
| Bumpers, gaskets, feet, flex grips | **TPU 95A** | Elastic, vibration-damping; prints slow, needs direct drive |
| Living hinges, flexible features | **PETG** | 200-300% elongation vs PLA's 2.5-6% |

Then read **only** the chosen material's file: [material-pla.md](material-pla.md), [material-petg.md](material-petg.md), [material-abs.md](material-abs.md), [material-asa.md](material-asa.md), [material-tpu.md](material-tpu.md).

## Step 3: Prompt Dimensional-Consistency Audit (before the first CAD call)

Do this **before** calling any SolidCraft create/edit tool. It catches the errors SolidCraft cannot: the prompt was internally inconsistent, or missing a fit dimension.

1. **Extract every dimension from the prompt/spec into a table.** One row per dimension: `name | value | unit | source` (user text, datasheet, standard, inferred).
2. **Check stack-ups close.** For every enclosure/bracket: `wall + clearance + component + clearance + wall = outer_dim`. For every mating pair: hole = peg + fit allowance. For every assembly: sum of part heights = overall height. State each equation and the arithmetic.
3. **Check hardware matches.** Fastener clearance holes, heat-set insert bores, captive nut pockets, bearing seats — match the real part's spec. Pull the hardware number from the user or a datasheet; don't invent it.
4. **Check the build volume.** Every bounding box ≤ printer's usable volume (P1S/X1C: ~220 × 256 × 250 centred unless the full-bed clip is used — see [printer-configuration.md](printer-configuration.md)).
5. **Stop and ask on any conflict**, any missing dimension that decides a fit, or any underspecified hardware. Never guess a fit-critical value. Underspecified non-critical dimensions (cosmetic radii, text size) may be inferred with a one-line note.

A clean audit (table + equations + "all stack-ups close" or the explicit conflict) is a mandatory artifact of the design turn — the user can inspect it before any CAD runs.

## Step 4: Support Strategy

**Default: support-free.** Supports waste material, mark surfaces, risk failures and add post-processing, and most models avoid them through orientation, geometry changes and self-supporting features: overhangs ≤ 45° from vertical; 45° chamfers under ledges; teardrop horizontal holes; features tapered from below; pointed (gothic) arches; short bridges instead of overhangs; splitting at overhang boundaries; built-in ribs and pillars. Details are in [fdm-design-principles.md](fdm-design-principles.md), which you need only for harder cases.

If the model is feasible both ways, ask: *"This can print without supports (with some compromises like chamfered undersides or a split), or with supports for a cleaner shape. Which do you prefer?"* If supports are unavoidable (internal cavities, deep recesses), say why, minimise them, and check for soluble-support capability. With no answer, go support-free.

## Workflow

The same steps for a single part or an assembly.

1. **SolidCraft MCP, printer, material, supports** (Steps 0-2 and 4), loading their references.
2. **Prompt audit** (Step 3). Table + stack-ups + build-volume check + hardware check. Stop on conflict.
3. **Orientation.** Choose the print orientation that removes supports first, then puts the primary loads along the layers (XY). Model with Z = 0 as the build plate.
4. **Acceptance list and design summary.** Restate the requirements as a **numbered, measurable list** with units and tolerances ("fits 18 mm tube → bore 18.30 mm, tol ±0.1", "overall depth ≤ 21 mm"), plus orientation, support strategy, structure and key dimensions. Resolve any remaining open question before building.
5. **Pre-declared check list.** Before any CAD call, write the check table that the post-build gate will run (Step 8 below): `# | critical dimension | expected value (mm) | tolerance (mm) | SolidCraft MCP tool`. This fixes what "done" means in numbers.
6. **Build in SolidCraft.** Send one CAD call per logical feature using SolidCraft's own skills (`solidcraft-modeling`, `solidcraft-editing`) as the syntax authority. Encode every parameter as an explicit named value with a literal mm number. Build in print orientation on Z = 0. For an assembly, every printed part is its own body named clearly, plus a `clash_<pair>` body for every mating/moving pair (an intersection of the pair in its assembled pose; must report empty volume).
7. **Save the deliverables now.** Export STL for each printable part, plus a project STEP (SolidCraft `export` MCP capability). **On a Bambu Lab printer, also make the project 3MF now** ([bambu-3mf-export.md](bambu-3mf-export.md)): it opens in Bambu Studio with the print settings applied. Doing this **before** the gate means a slow or stalled measurement run can't cost the user their files. Re-export after any fix.
8. **Post-build measurement gate.** Run every check from Step 5 with SolidCraft measurement tools and record `expected / measured / pass-fail` per row. Then check the universal guards: one body per printed part, flat face on Z = 0, bounding box inside the build volume, every wall ≥ the material minimum. A `screenshot` is for the user only — a screenshot never counts as a check. **Don't declare done while any row fails.** See [Measurement gate](#measurement-gate) for the full procedure.
9. **Design review:** read [design review](#design-review), triage findings, fix and re-run the gate.
10. **Hand off** ([After generation](#after-generation)).

**Assemblies:** make each part its own body with a material-appropriate tolerance (PLA 0.2, PETG 0.3, ABS 0.4 mm for sliding fits — see the material files), and keep an `assembly` view. Document each part's print orientation in the design notes. Add a `clash_*` body for every mating or moving pair so the gate proves they don't collide.

## Modifying an existing model

Read the design notes first (overall dimensions, printer, material, terminology map, common modifications). They give the printer, material, terminology map and common modifications, so don't re-ask Steps 0-2 or reload their references unless the change affects them (a material change does). Make the change through the parameters the notes name, keep the acceptance list, and update the notes (dimensions, what changed). Then re-run the audit on any dimension you changed, re-run the gate on every affected part, and save the deliverables.

## Dimensional discipline

Every dimension in the model is an explicit named parameter with a literal mm value. Derived values are allowed only as one-line arithmetic of named parameters with the resulting literal stated inline. No opaque formulas; no values that cannot be checked by measuring the finished model.

```
PRINTER_BUILD_X = 256                  # mm
NOZZLE = 0.4                           # mm
EXTRUSION_W = NOZZLE * 1.125           # = 0.45 mm
WALL = EXTRUSION_W * 4                 # = 1.80 mm
FUDGE = 0.01                           # mm, boolean-op overlap
TOL_SLIDE_PETG = 0.30                  # mm, radial clearance
HOLE_COMP = 0.30                       # mm, measured hole shrink on this printer+material
BORE_18 = 18 + HOLE_COMP + 0.15        # = 18.45 mm, 18 mm shaft, bearing fit
OUTER_Y = WALL + TOL_SLIDE_PETG + 50 + TOL_SLIDE_PETG + WALL  # = 54.40 mm
```

Every critical dimension above is **directly measurable** on the finished model with SolidCraft's `measure` tool.

## Design Notes Header

Every exported design carries a design notes block (as the STEP file comment, the model description in SolidCraft, and inline in any companion README). It lets a later session modify the model without the original conversation. 15-30 practical lines covering:

1. **What it is:** plain-English name, purpose, the problem it solves. Assume the reader has never seen it.
2. **Physical context:** where it lives, what it mounts to or interfaces with (product names and SKUs if known), the environment, loads.
3. **Design decisions:** why this shape, structure and print orientation over the alternatives, non-obvious trade-offs.
4. **Terminology map:** `"user term" → param_name` for every user-facing feature, so a later session can turn "make the shelf thicker" into the right edit.
5. **Common modifications:** likely change requests and the parameters to adjust, with their constraints (structural minimums, build-volume maximums, tolerance rules, perimeter counts).
6. **Overall dimensions:** bounding box (W×D×H), the printer and build volume it targets, the coordinate system (Z = 0 = build plate), and any use-vs-print orientation mapping.
7. **Print settings:** material, layer height, walls/perimeters, infill, supports, orientation, special notes (drying, enclosure, cooling).

Every claim in the notes must be true of the geometry: the measurement gate checks the dimensions, and the design review checks the rest.

## Part names

A plain name is a **printed part**, modelled in its print orientation on Z = 0 as one connected body. Other names are reserved:

- `all`, `assembly*`, `explode*`, `section*`, `view*`: views, never printed.
- `plate_*`, `*_parts`: print layouts with several bodies.
- `clash_*`: interference checks. Each is an intersection of a mating or moving pair in its assembled pose (for a mechanism: at rest, mid-travel and end of travel). Must report empty volume via SolidCraft's interference/clearance tool. Pose parts that rest on each other `FUDGE` apart: faces that touch still look like an interference layer.
- `check_*`: your own diagnostics.

## Critical Rules

The load-bearing FDM invariants, referenced throughout.

1. **Material-aware design:** wall thickness, tolerances and features change per material, so read the material reference.
2. **Model in print orientation:** Z = 0 is always the build plate, so the preview looks exactly as printed. Decide orientation before designing features, and put primary loads in the XY plane. If the part is used in another orientation, document the mapping in the notes.
3. **Parameters at top:** every dimension the user might adjust is a named variable with a comment and a literal mm value.
4. **Nozzle-aware walls:** wall thickness is an integer multiple of the extrusion width (nozzle × 1.125). No fractional perimeters.
5. **Boolean overlap:** every subtract/intersect cutter overshoots the faces it cuts by `FUDGE = 0.01 mm`. Coincident faces produce broken geometry even in parametric CAD.
6. **Bottom chamfers, top fillets:** 45° chamfers on bottom surfaces are self-supporting; fillets on top are cosmetic. No sharp internal corners (minimum 1 mm fillet for stress).
7. **Elephant-foot compensation:** apply `EF_CHAMFER` (0.3-0.5 mm at 45°) to every bottom edge.
8. **Holes oversize:** a bore is `nominal + hole compensation + fit allowance`, two separate numbers. Use the user's measured compensation if memory or the model notes have one. Otherwise use this default, measured on one Bambu X1C (0.4 mm nozzle, PETG): compensation **+0.30 mm**; allowance **-0.08** press (interference: 0.00 slides), **+0.15** bearing, **+0.30** free-running. Where a fit matters, offer the ladder coupon in [printing-guidelines.md](printing-guidelines.md).
9. **No magic numbers:** every numeric value is a named parameter or derived from named parameters (with the literal result shown).
10. **Prefer ribs over thick walls:** a 1.6 mm rib is stronger per gram than a 5 mm solid wall.
11. **Support-free by default:** choose orientations, chamfers, teardrops and splits that eliminate supports. Accept supports only when the geometry truly needs them, then minimise contact and document why in the print settings.
12. **Assert what you claim:** every measurable acceptance criterion, and every functional claim in a comment or README ("snaps in after 0.8 mm", "clears the cam"), is a row in the pre-declared check list and is measured by the gate, or is labelled unverified.
13. **Verify by measuring, then peer-review by looking:** never hand off a model you haven't run the measurement gate on. The deterministic gate comes first, then a fresh-eyes [Design Review](#design-review). Visual review is necessary but not sufficient. Screenshots never substitute for measurements.

## Mechanical Parts

For gears, snap-fits, living hinges and joints, see [mechanical.md](mechanical.md). Material-critical notes:

- **Snap-fits:** PETG excels (5-8% strain), ABS is good (3-5%), PLA is fragile (1-1.5% max), TPU is nearly unlimited for elastic latches.
- **Living hinges:** PETG only (0.4 mm thick, 50,000+ cycles). PLA breaks within 50-100 cycles; ABS is marginal.
- **Metal fasteners:** a metal screw goes into a heat-set insert, a captive nut or a ~50% self-tap hole, never a printed metric thread.
- **Flexing features** (fins, barbs, cantilevers, springs) bend **within the layer plane**. Bending across layers delaminates them.

## Patterns

Read one only when its trigger matches.

- [pattern-fasteners.md](pattern-fasteners.md): the design takes a screw, bolt, threaded stem, nut or heat-set insert.

## Measurement gate

A **hard, deterministic gate** that every part must pass before the review and before hand-off. Run it in SolidCraft (headless or GUI-attached) after the build and after any structural change.

**1. The pre-declared check table (Step 5 above) is executed row by row.** For each row:

| # | Critical dimension | Expected (mm) | Tolerance (mm) | MCP tool | Measured | Pass/Fail |
|---|---|---|---|---|---|---|

Pick the `MCP tool` per row:

- **Linear dimension between faces or points** — `measure` (distance between two refs).
- **Hole diameter, boss diameter, radii, cylinder axes** — `measure` on circular edge or `inspect_design` on the feature.
- **Minimum wall thickness** — `body_topology` to list the thin-wall report, or `measure` on the two parallel faces.
- **Mating fit** — SolidCraft interference/clearance check on the two bodies in the assembled pose. For a sliding fit, the clearance between hole wall and shaft must land in the material's sliding-fit band.
- **No collision** — interference check on every `clash_*` pair, in rest / mid-travel / end-of-travel poses. Must report zero overlap volume.

**2. Universal guards (every printable part):**

- **One body** per printed part (SolidCraft `body_topology` reports a single solid, no stray surfaces or wires).
- **Flat face on Z = 0** (SolidCraft reports the bottom face coplanar with the build plate, area ≥ the design's intended footprint).
- **Fits the build volume** (bounding box X,Y,Z inside the printer's usable area; for X1/P1 full-bed, confirm the front-left exclusion is respected unless the stopper-clip mod is called out).
- **Minimum wall** measured ≥ the material's minimum (PLA 1.2, PETG 1.2, ABS 1.6, ASA 1.6, TPU 95A 1.2 mm for 0.4 mm nozzle).

**3. Clash parts must report empty.** Each `clash_*` feeds the interference tool; any non-zero overlap is a collision. Pose touching parts `FUDGE = 0.01 mm` apart: faces that only touch still look like overlap.

**4. Report `expected / measured / pass-fail` per row.** Then state what you confirmed:

> "Gate PASS on 2026-12-20: all 8 rows measured within tolerance; min wall 2.41 mm (spec ≥ 1.6 mm); bbox 118.4 × 76.0 × 42.2 mm inside P1S 220 × 256 × 250 centred envelope; clash_lid_base empty; clash_hinge_closed empty. Residual: real M3 heat-set insert pull-out needs a test print."

**Screenshots are for the user, never for the gate.** A screenshot of a measurement line is fine as a courtesy image, but the number comes from the measurement tool.

**Lightweight re-gate** after a minor tweak: re-measure only the rows the change touches, plus the universal guards for the changed part.

**Residuals:** acceptance criteria that only a real print can confirm (actual thread engagement in metal, bearing press-fit after the first push, membrane feel) stay residuals, reported to the user, never silently passed.

## Design Review

A **fresh-eyes peer review** of the generated model. Spawn it only after the measurement gate is green. The review covers what the gate can't: whether the geometry looks right in the views, whether the mechanism makes sense, qualitative acceptance criteria, and FDM-rule compliance.

**What to give the reviewer**

- the SolidCraft project file or shared session;
- the pre-declared check list and the gate's measured results;
- the numbered acceptance criteria;
- the printer and material;
- the orientation (Z = 0 = build plate), supports strategy and expected deliverables (STL files, 3MF files).

**What the reviewer does**

1. **Reads the design notes and acceptance list.** Reviews the actual geometry, not a memory.
2. **Renders views via SolidCraft `screenshot`:** at minimum an isometric, a top, a front, a right, plus a section cut for internal features (bores all the way through? wall thickness? thread engagement? fit between mating parts?). For an assembly, assembled and exploded views.
3. **Confirms the qualitative acceptance criteria** — the ones needing an eyeball rather than a measurement (correct shape, sensible mechanism, looks like what the user asked for).
4. **Walks the checklist** (file structure, Critical Rules, support-free compliance, mechanism sanity, shape correctness) and returns findings as `severity · what · where · suggested fix`.

**No fixed reviewer model.** Pick whichever reviewer model the host agent system offers; the review is a prompt, not a privileged tool. Record the reviewer in the design notes (`Final review: YYYY-MM-DD, <reviewer identity>`). A different reviewer on a later session is fine.

**Triage** findings — fix real issues, re-run the gate and re-export after any structural fix, push back on findings that are wrong or out of scope. Surface genuine trade-offs to the user. If the review returns nothing, say so and hand off the gated files with that caveat. Don't loop.

### Review tiers

- **Full review.** Required for initial generation, major structural changes (new load-bearing features, added/removed parts, splitting), orientation changes and material changes.
- **Lightweight check** (yourself, no sub-agent). Parameter tweaks, cosmetic changes, small non-structural features. Re-run the gate on the changed parts and ask: did this create an unsupported overhang, break a nozzle-width multiple, or introduce a coincident face?

After 3-5 cumulative minor changes, offer a full review. Don't force it.

## After Generation

Hand off:

- the SolidCraft project file (session save, or `.step` export);
- the STL per printable part, from SolidCraft `export`;
- the Bambu project `.3mf` from Workflow step 7 (Bambu Lab printers);
- any courtesy `screenshot` renders.

Never hand off only the project file — slicers can't open SolidCraft native sessions. Name the file to open first (the `.3mf` on a Bambu printer, otherwise the STL). Then give a short summary: what the gate measured (its PASS line), what the review changed, and the residuals only a print can confirm.

- **New users** (check memory for 3D-printing experience; none means new): offer help getting the model viewed, exported and printed, including installing Bambu Studio / OrcaSlicer. Walk through [printing-workflow.md](printing-workflow.md) if they accept, then save a note that they've been introduced.
- **Bambu Lab printer:** the project 3MF from step 7 is the file to open in Bambu Studio or OrcaSlicer. Without Python, or if the user slices in something else, hand off the STL with the print settings for manual entry.

## References

| File | Load when |
|---|---|
| [solidcraft-mcp-reference.md](solidcraft-mcp-reference.md) | Step 0, always |
| [printer-configuration.md](printer-configuration.md) | Step 1, always |
| [material-pla.md](material-pla.md) / [material-petg.md](material-petg.md) / [material-abs.md](material-abs.md) / [material-asa.md](material-asa.md) / [material-tpu.md](material-tpu.md) | Step 2, the chosen material only |
| [bambu-3mf-export.md](bambu-3mf-export.md) | When making a Bambu 3MF |
| [fdm-design-principles.md](fdm-design-principles.md) | Only for hard support-free or structural cases |
| [printing-guidelines.md](printing-guidelines.md) | Only for tolerance or overhang data the material file lacks |
| [mechanical.md](mechanical.md) | Only for gears, snap-fits, hinges, joints (threads: [pattern-fasteners.md](pattern-fasteners.md)) |
| [pattern-fasteners.md](pattern-fasteners.md) | The design takes a screw, bolt, threaded stem, nut or insert |
| [printing-workflow.md](printing-workflow.md) | Only for a new user's export-to-print walkthrough |
