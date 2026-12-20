# TPU 95A Material Reference

Thermoplastic polyurethane, shore 95A (semi-rigid). The default **flex** material for bumpers, gaskets, feet, grips, vibration dampers and interference-fit sleeves. Printed on direct-drive extruders; Bowden setups string and under-extrude it.

**Print settings (for the design notes):** nozzle 220-235 C (start 225), bed 50-60 C, fan 50-100% (less on the first layer), **direct drive strongly preferred**, no enclosure needed. Hygroscopic: dry at 50-55 C for 4-6 h before critical prints. Print speed is the main lever: 20-30 mm/s outer walls, 25-40 mm/s infill, 15-20 mm/s first layer. Retraction 0.5-1.5 mm at 20-25 mm/s (shorter and slower than PLA/PETG).

## Properties

| Property | TPU 95A | Reference (PETG) |
|---|---|---|
| Shore hardness | 95A (~45D) | — (rigid) |
| Tensile strength | 25-40 MPa | 50-60 MPa |
| Young's modulus | 50-90 MPa | 2000-2200 MPa (~30-40x stiffer) |
| Elongation at break | 400-550% | 150-300% |
| Compression set (24 h, 23 C) | 20-30% | — |
| Tear strength | 60-100 kN/m | — |
| Rebound resilience | 35-45% | — |
| Tg | ~−35 C | 75-85 C |
| HDT (0.45 MPa) | ~60-70 C | 65-70 C |
| Shrinkage | 0.6-1.2% | 0.3-0.8% |
| Layer adhesion | 85-95% of bulk | 90-95% of bulk |

**Anisotropy is low.** TPU's rubber-like elongation hides most XY/Z strength differences in use. Treat it as mostly isotropic for design purposes, but still orient flex features so bending runs **within the layer plane**.

## Design Rules

**Walls** (minimum / recommended): bumpers and feet 1.2 mm (3 perimeters) / 1.6 mm; gaskets 0.8 mm (2 perimeters) / 1.2 mm; grips and sleeves 1.6 mm / 2.0 mm; structural flex (hinges, dampers) 2.0 mm (5 perimeters) / 2.4 mm. **Minimum wall 1.2 mm** on a 0.4 mm nozzle — below that TPU under-extrudes and tears.

**Infill:** gyroid 15-30% is the TPU sweet spot. Higher infill (>50%) makes the part stiffer than intended; use thicker walls instead. For a soft feel, 10-15% gyroid with 2 perimeters gives maximum compliance. For a bumpy foot or a sprung damper, 20-25% gyroid with 3-4 perimeters balances stiffness and absorption.

**Overhangs: AVOID.** TPU droops heavily once unsupported. Keep every overhang ≤ 30° from vertical; past that, cooling can't hold the filament in place. **Bridges don't work** on TPU — the filament stretches as it crosses, pulls off the opposite side, and leaves a sag. Design around bridges with pillars, split parts, or reorient so the bridge becomes a short overhang.

**No supports if possible.** Supports fuse to TPU and tear it when removed. Reorient, split, or chamfer instead.

**Stringing:** chronic on TPU because the filament is elastic. Minimise travel moves, enable combing, keep retraction short (0.5-1.5 mm), and leave a 10 s dwell between adjacent small features so the string can be wiped.

### Interference-fit inserts and gaskets (TPU's superpower)

TPU takes an **interference fit** cleanly: unlike rigid filaments, it deforms to absorb an oversize peg and springs back for grip. This is the main design pattern for TPU parts.

| Fit type | Oversize on rigid peg entering TPU bore | Notes |
|---|---|---|
| Light interference (sliding grip) | +0.05 to +0.15 mm | Pulls off with hand force; good for lids and caps |
| Medium interference (press fit) | +0.15 to +0.30 mm | Needs tool or firm press; stays put under normal use |
| Heavy interference (locked) | +0.30 to +0.50 mm | Permanent; use for a rubber bumper over a steel peg |

Measure the actual rigid peg with calipers; set the TPU bore to `rigid_diameter − oversize`. Still include the usual hole compensation (0.20-0.30 mm shrink on the printed hole) — subtract the oversize from the compensated bore, not from the nominal. The measurement gate reads bore diameter directly with SolidCraft `measure`; interference (negative clearance) shows up in the interference check.

**Gaskets:** flat TPU gaskets 0.8-1.5 mm thick seal well on printed surfaces. Compress to 70-80% of thickness for a static seal, 80-90% for a dynamic one. O-ring-style printed TPU rings handle short-stroke motion.

**Feet and bumpers:** mushroom or domed profile, 1.5-3 mm tall, 10-20 mm diameter at the contact face, 15-25 mm at the base. Interface with the rigid part through a **1-layer overlap in a multi-material print**, a heat-set insert, or a captive dovetail.

### Clearances for mating parts

TPU-to-TPU is rare. TPU-to-rigid uses the interference-fit table above. If you need a sliding fit between a TPU sleeve and a rigid shaft, 0.1-0.2 mm radial clearance is usually enough — TPU's flex eats small misalignments.

### Living hinges

TPU makes **the toughest living hinges** of any common filament: 1-3 mm thick strips bend repeatedly without fatigue failure. But they're floppy, not springy. If you want the hinge to return to a resting pose, use PETG (0.4-0.5 mm, snappy) instead of TPU.

## Failure Modes

- **Under-extrusion on a Bowden setup:** TPU compresses between the extruder gears and the hotend. Direct drive avoids this. On a Bowden, drop speed to 10-15 mm/s and expect patchy coverage.
- **Stringing and oozing:** nearly inevitable. Clean with a heat gun or pass a hot nozzle over the surface. Design flat visible faces vertical, so stringing collects on the inside.
- **Bridge/overhang droop:** build around them; they don't print.
- **Bed-release failure:** TPU grips PEI very strongly — the first layer may lift the plate with it. Use glue stick as a release agent, or a smooth PEI/garolite plate. If the model won't release, let the bed cool to room temperature.
- **Compression set:** a TPU gasket held compressed for weeks stays partly compressed. Expect 20-30% permanent set after 24 h at 23 C. For a long-dwell seal, size the cross-section 15-20% larger.

## Print Orientation

- **Flat face on the build plate.** TPU adheres hard; a small contact face may not release cleanly.
- **Flex direction in the XY plane.** Even though TPU is nearly isotropic in strength, layer lines still show mechanical anisotropy on repeated bending. Fold across layers tears faster than fold within a layer.
- **Hide stringing on inner faces.** Orient so the cosmetic face is on the plate or on the +Z top.
- **No ceilings over 10 mm** without a pillar. Design the ceiling as a short bridge or domed to a peak.

## Environment

- **Heat:** HDT around 60-70 C. Fine for feet on a desk, not for an engine bay.
- **UV:** poor outdoors; yellows and embrittles within 6-12 months. For outdoor flex, use ASA or a UV-stabilised TPU grade.
- **Chemicals:** resists oils, greases, water and dilute acids. Dissolves in strong solvents (DMF, THF). Not food-safe.
- **Smell:** mild while printing; ventilate normally.
