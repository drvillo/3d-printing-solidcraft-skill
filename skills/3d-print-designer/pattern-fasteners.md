# Pattern: fasteners

**Use when:** the design takes a screw, bolt, threaded stem, nut or heat-set insert, or two printed parts screw together.

## Choose

| Option | When | Refits | Space |
|---|---|---|---|
| Heat-set insert | Load or torque matters | Many | Boss ≈ 2 × insert hole |
| Captive nut | High clamp load, no insert or iron | Many | Nut across-corners + 2 walls, and a way in |
| Self-tap hole | No room for a nut, nothing to buy | A few | 2.75 wall round the pilot at M8 |
| Printed thread | Plastic to plastic only (caps, jars), ≥ M10 | Many | Depth P/4 |

A metal screw never goes into a printed metric thread: it doesn't form.

## Rules

- **Axis vertical** where you can, so perimeters wrap the hole. A boss or hub taking an insert or a formed thread: ≥ 4 perimeters, 50-100% infill.
- **Clearance hole:** SKILL.md Rule 8, free-running: `D + HOLE_COMP + 0.30` (M3: 3.60 mm). Recess a head at head Ø + `HOLE_COMP`; a countersink at the top face is self-supporting.
- **Self-tap pilot:** `D − 0.4 × P` drawn, about 50% thread as printed. M8: 7.5 held, 7.0 seized. The rule gives M2 1.8, M3 2.8, M4 3.7, M5 4.7, M6 5.6, M10 9.4 — the loose end of published tables. Open the mouth to `D + 0.6` for `0.5 × D` so the thread forms only deeper; engage about `1.4 × D`; pre-form the thread once with a plain bolt. For a size not proven here, print the self-tap coupon (three pilots at `−step, 0, +step` across; keep the tightest that drives).
- **Insert:** the datasheet first. Otherwise typical drawn holes M2 3.2, M3 4.0, M4 5.6, M5 6.4 (well under the knurl Ø); depth = insert length + 1 mm; boss ≈ 2 × hole. Iron: PETG 200-220 °C, ABS/ASA 230-250 °C (inserts hold best in ABS), PLA per the datasheet.
- **Captive nut:** the pocket is a hexagonal prism sized across corners (`across_flats / cos 30°`). A pocket under a smaller hole leaves a hex ceiling: put it on the top face, slide the nut in from the side, or print one sacrificial layer and drill it out.
- **Printed thread:** axis vertical, downward flank ≤ 45° from vertical: trapezoidal, buttress with its flat face up, or a coarse triangular thread (helical linear extrude of a circle offset by `pitch / 8`, twist `−360 × length / pitch`). Radial clearance: PLA 0.2-0.3, PETG and ABS 0.25-0.35, ASA 0.25-0.35. Clash-check mating threads posed a whole number of pitches apart.

## Evidence

| Value | Printer, nozzle | Material | Result | Status | Source | Date |
|---|---|---|---|---|---|---|
| Printed M8×1.25 thread in a cone nut | Bambu, 0.4 | PETG | Didn't form; teeth broke driving it | **failed** | upstream caster-tube-insert v1 | 2026-07-25 |
| M8 self-tap Ø7.0 (~90% thread) | Bambu, 0.4 | PETG | Seized | **failed** | same, v2 | 2026-07-25 |
| M8 self-tap Ø7.5 (~50%), Ø8.6 × 4 mouth, 11 engaged, 2.75 wall, pre-formed | X1C, 0.4 | PETG | Held the caster | **proven** | same, v3 | 2026-07-25 |
| Self-tap M6 Ø5.0, M10 Ø9.3 (5.0 breaks the rule: use 5.6) | – | PETG | – | **designed, not printed** | upstream notes | 2026-07-25 |
| Insert and M2-M5 self-tap sizes, thread clearances, pull-out (insert 200-600 N, printed thread 50-150 N) | – | – | – | **typical** | published tables | – |

## Build recipes

The CAD syntax is SolidCraft's (`solidcraft-modeling` and `solidcraft-editing` own the exact calls). The recipes below describe what each feature *is*, in CAD-agnostic terms, so you know what to build.

### Clearance hole (free-running)

- Cylinder cut, axis vertical.
- Diameter = `screw_D + HOLE_COMP + 0.30` (M3: 3.60 mm for `HOLE_COMP = 0.30`).
- Extends `FUDGE` below and above the face it cuts.

### Head recess (for a socket-cap head)

- Shallow cylinder cut coaxial with the clearance hole.
- Diameter = head Ø + `HOLE_COMP`.
- Depth = head height + 0.2 mm.

### Countersink (for a flat-head screw)

- Conical cut at the top face, 90° included angle.
- Top Ø = head Ø + `HOLE_COMP`.
- Depth drives the taper.
- A top-face countersink self-supports; a bottom-face one needs supports.

### Self-tap hole (metal screw into printed plastic)

- Pilot cylinder cut, axis vertical.
- Pilot Ø = `screw_D − 0.4 × pitch` (M8×1.25: 7.5 mm).
- Pilot depth = `1.4 × screw_D`.
- Mouth (lead-in): a wider cylinder cut on top of the pilot, Ø = `screw_D + 0.6`, depth = `0.5 × screw_D`. The thread forms only in the narrow lower part.
- Surround the pilot with ≥ 4 perimeters (at 0.4 mm nozzle: ≥ 2.75 mm wall).
- Pre-form the thread once with a plain bolt before using the final fastener.

### Heat-set insert boss

- Boss = short cylinder standing on Z = 0, OD ≈ 2 × insert hole, axis vertical.
- Insert hole = cylinder cut from the top face, Ø per the datasheet (typical PETG: M3 4.0, M4 5.6, M5 6.4 mm), depth = insert length + 1 mm.
- Optional 45° flare at the boss base (OD + 2 mm at Z = 0, OD at Z = 1 mm) for a self-supporting fillet at the plate.

### Captive nut pocket

- Hexagonal prism cut, sized across-corners: diameter = `(across_flats + HOLE_COMP + 0.1) / cos 30°`.
- Depth = nut thickness + `HOLE_COMP`.
- Access: either put the pocket on a side face (slide-in), on the top face (drop-in, no overhang), or on the bottom face with one sacrificial layer that the user drills out.
- The clearance hole for the screw passes through the ceiling of the pocket.

### Printed coarse thread (plastic-to-plastic only, ≥ M10)

- Helical extrude of a circular cross-section along the thread axis.
- Cross-section diameter = `d − 2 × (pitch / 8)` for the body, plus `radial_clearance` on the internal cut.
- Twist = `−360 × length / pitch`.
- Downward flanks stay ≤ 45° from vertical so they self-support.
- Radial clearance on the internal cut: PLA 0.2-0.3, PETG 0.25-0.35, ABS/ASA 0.25-0.35 mm.
- Clash-check the mating pair at a whole number of pitches apart; the interference check must report zero.

### Self-tap coupon (for a size not proven here)

- Three pilots in a row, centre-to-centre `screw_D + 6` mm.
- Pilot diameters: `pilot − step`, `pilot`, `pilot + step` (`step` 0.1 mm).
- Engage `1.4 × screw_D`.
- Drive the actual screw into each; keep the tightest one that drives without seizing. Write that pilot into the model's design notes and the user's memory.

## Measurement gate rows (pre-declared)

For every fastener feature the design adds, add a row to the pre-declared check table before building:

| Feature | Expected (mm) | Tolerance | MCP tool |
|---|---|---|---|
| Clearance hole Ø | `screw_D + HOLE_COMP + 0.30` | ±0.05 | `measure` on circular edge |
| Head recess Ø, depth | per table above | ±0.05 | `measure` × 2 |
| Self-tap pilot Ø | `screw_D − 0.4 × pitch` | ±0.05 | `measure` on circular edge |
| Self-tap engagement length | `1.4 × screw_D` | ±0.1 | `measure` |
| Heat-set bore Ø, depth | datasheet | ±0.05 | `measure` × 2 |
| Boss OD, boss-wall thickness | ≥ 2 × bore, ≥ 2.75 mm at M8 | ±0.1 | `measure`, `body_topology` thin-wall |
| Nut pocket across-corners, depth | per formulas above | ±0.1 | `measure` × 2 |
| Thread clearance (internal vs external, assembled) | `radial_clearance` | ±0.05 | interference / clearance check |
