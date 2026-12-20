# Mechanical Parts Patterns

Screws, inserts, nuts, threads and bosses are in [pattern-fasteners.md](pattern-fasteners.md). The CAD syntax for every recipe below comes from SolidCraft's own `solidcraft-modeling` / `solidcraft-editing` skills; this file names the engineering rules.

## Gears

### Parameters

| Parameter | Typical value | Notes |
|---|---|---|
| Teeth count | 20+ | Below ~17 at 20° pressure angle, undercut. Use profile shift or BOSL2's involute to go lower. |
| Module (tooth size) | 1.0-2.0 mm | Larger module = bigger teeth, higher torque. |
| Pressure angle | 20° | Standard. |
| Backlash (print tolerance) | 0.2-0.3 mm | PLA 0.2, PETG 0.3, ABS/ASA 0.4. |
| Face width (thickness) | 2-3 × module | Thinner teeth lose load capacity; thicker ones waste time. |

### Tooth profile

- **Involute** is the right profile for gears meshing under load (contact ratio ~1.4, uniform angular velocity). Use SolidCraft's parametric gear feature if it has one, or import a BOSL2-generated STEP (`spur_gear()`), or sketch an involute by equation.
- **Trapezoidal approximation** is fine for hand-turned, light-duty gear trains (toys, display dials). Flat-flank teeth; backlash varies through the cycle.
- **Rule of thumb for an involute design:** at least 17 teeth at 20° pressure angle to avoid undercut; aim for contact ratio > 1.2 for smooth running under load.

### Meshing two gears

```
center_distance = (teeth_A + teeth_B) × module / 2    # mm
```

Rotate the second gear by half a tooth (`180° / teeth_B`) so the teeth mesh. Verify with a SolidCraft interference check: the overlap volume between two meshing gears should be zero at rest, and still zero through one full rotation of the smaller gear (sample 12 poses).

### Print orientation

**Flat.** Teeth face up/down, hub bore axis = Z. All tooth loads are in the XY plane (along the layers), where FDM is strongest. A gear printed on its edge would see hoop loads across the layers — don't.

## Snap Fits

### Cantilever snap

Geometry:

- **Beam:** rectangular cantilever, length L, cross-section W × T.
- **Hook:** triangular bump at the beam tip, projecting `overhang` outward.
- **Lead-in ramp:** 30-45° slope on the hook so insertion deflects the beam smoothly.
- **Deflection stop:** a facing wall `max_deflection` away from the beam, preventing over-bending.

Design rules (material in brackets `(PLA, PETG, ABS, ASA)`):

| Parameter | Rule | PLA | PETG | ABS | ASA |
|---|---|---|---|---|---|
| Max design strain | ε at the beam root | 1.0-1.5% | 5-8% | 3-5% | 3-5% |
| Beam L : T ratio | ≥ 10:1 flexible; shorter stiffer | 10:1 min | 10:1-15:1 | 5:1 | 5:1 |
| Overhang (hook depth) | — | 0.3-0.5 mm | 0.5-1.0 mm | 0.8-1.5 mm | 0.8-1.5 mm |
| Root fillet | Stress concentration | ≥ 1 mm | ≥ 0.5 mm | ≥ 0.5 mm | ≥ 0.5 mm |
| Repeat engagements | If > 10 cycles | single use | ✓ | ✓ | ✓ |

Print orientation: beam axis in the XY plane so the hook bends within the layers. Across-layer bending delaminates.

### Annular (ring) snap

Cylindrical boss with an external bump, snapping into a bore with a matching groove. Spreads stress around the ring instead of a single root fillet.

- **Rib profile:** 0.5-1.0 mm projection, 30-45° lead-in.
- **Bore groove:** matching profile, 0.1-0.2 mm radial clearance.
- **Print orientation:** axis vertical. The bump bends radially within each layer.

Preferred over cantilevers on PLA (PLA cantilevers crack at the root).

## Living Hinges

- **PETG:** the sweet spot. 0.4-0.5 mm thick, ≥ 5 mm wide, 50k+ cycles.
- **TPU 95A:** nearly unlimited cycles but floppy; good for fabric-like hinges, bad for anything that needs a resting pose.
- **PLA:** avoid. Breaks within 50-100 cycles.
- **ABS/ASA:** marginal; up to a few hundred cycles.

Geometry:

- Hinge strip: full length of the join, 0.4-0.5 mm thick (for PETG at 0.4 mm nozzle), tapered from 2-3 mm thick over 2-3 mm into the surrounding panel.
- **Print the hinge perpendicular to the layers** so it bends along the layer lines, with 0% infill in the hinge (single-wall is strongest).
- Work it in with 5-10 slow first bends after printing.

## Pin Joints / Hinges

**Knuckle (the female half):**

- Short cylindrical boss with a through-hole.
- Hole Ø = pin Ø + fit allowance (sliding fit: PLA 0.4, PETG 0.5, ABS/ASA 0.6 mm diametral).
- Wall around the hole ≥ 4 perimeters (1.6 mm at 0.4 mm nozzle).

**Pin (the shaft):**

- Cylinder, OD = pin nominal − fit allowance / 2 on each side.
- Length = sum of knuckle widths + small clearance.
- Printed-pin alternative: a metal rod (a cut nail, music wire, 1/8" dowel pin) through a plain hole is more reliable than a printed pin.

Interleave knuckles from two parts, insert pin through all.

## Dovetail Joints

**Male rail:**

- Trapezoidal cross-section, wider at the top than at the base.
- Angle 15-20° from vertical.
- Length along the slide direction; print oriented so the slide axis is vertical for a strong joint, or flat for an easy-print joint (choose per priority).

**Female slot:**

- Matching trapezoidal cross-section, inset by the material tolerance per side (PLA 0.2, PETG 0.3 mm).
- Clash-check the male inserted fully into the female — the interference check must report zero overlap volume along the full slide.

## Bearing Seats

**Press fit (bearing stays in seat):**

- Cylindrical cut, Ø = `bearing_OD − 0.1 mm` (PLA) or `bearing_OD − 0.05 mm` (PETG, ABS). Interference of 0.05-0.10 mm diametral.
- Depth = bearing height + `0.1-0.2 mm` clearance.
- Lead-in chamfer at the top: 0.5 mm × 45° so the bearing starts straight.

**Running clearance (bearing rotates in seat):**

- Cylindrical cut, Ø = `bearing_OD + 0.2 mm`.

**Common bearing dimensions:**

| Bearing | ID | OD | Height |
|---|---|---|---|
| 608 (skate) | 8 | 22 | 7 |
| 625 | 5 | 16 | 5 |
| 695 | 5 | 13 | 4 |
| MR148 | 8 | 14 | 4 |

Always measure the actual bearing with calipers before committing; tolerances vary by brand.

## Measurement gate rows (pre-declared)

For every mechanism feature, add the matching row to the pre-declared check table:

| Feature | Expected | Tolerance | MCP tool |
|---|---|---|---|
| Gear centre distance | `(teeth_A + teeth_B) × module / 2` | ±0.05 mm | `measure` |
| Gear mesh (at rest, mid-rotation) | 0 overlap, > 0.1 mm clearance | — | interference / clearance check |
| Snap root fillet radius | ≥ material rule | ±0.1 mm | `measure` on arc |
| Snap travel (beam tip deflection to clear the hook) | > `overhang` | — | `measure` in deflected pose |
| Hinge knuckle Ø, pin Ø | per fit table | ±0.05 mm | `measure` × 2 |
| Dovetail slide clash (fully inserted) | 0 overlap | — | interference check |
| Bearing seat Ø, depth | per fit table | ±0.05 mm | `measure` × 2 |
