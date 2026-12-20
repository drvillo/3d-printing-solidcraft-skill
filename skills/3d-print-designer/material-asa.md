# ASA Material Reference

Acrylonitrile styrene acrylate. The **outdoor/UV/weather** material: ABS's engineering properties with proper UV stability. The default when the part lives outside, under direct sun, or in a hot car, and ABS or PETG isn't good enough.

**Print settings (for the design notes):** nozzle 245-260 C (start 250, +5 on the first layer), bed 100-110 C, fan 0% for the first 3-4 layers then 10-20% maximum (0% for structural parts), 8-15 mm brim. Dry at 80 C for 4-6 h.

**Enclosure and ventilation (put both in the print settings notes):**
- **Enclosure required** (50-70 C ambient; passive enclosures with the bed at 110 C usually hit this). Open-air ASA prints warp, crack and delaminate within the first 30 minutes on any part over ~60 mm. The Bambu P1S / X1C / X1E, Prusa Core One / XL enclosed builds, and Voron enclosures all suit it.
- **Ventilation mandatory.** ASA emits styrene, acrylonitrile and ultrafine particles — same hazards as ABS, similar magnitude. Vent the enclosure outdoors or through HEPA + activated carbon; never print it regularly in an unventilated room.

## Properties

| Property | ASA | vs ABS | vs PETG |
|---|---|---|---|
| Tensile strength (bulk / printed XY) | 45-55 / 30-40 MPa | ≈ / ≈ | ≈ / ≈ |
| Flexural strength | 70-90 MPa | +10% | +10-20% |
| Young's modulus | 1.8-2.4 GPa | ≈ | ≈ |
| Elongation at break (bulk / printed) | 15-35% / 5-15% | −30% / ≈ | −50% / −60% |
| Impact (Izod, notched) | 8-15 kJ/m² | −20% | 2x better |
| Tg / HDT (0.45 MPa) | 100-110 C / 85-100 C | ≈ | +25 C |
| Shrinkage | 0.4-0.9% | ≈ | ≈ |
| UV stability | Excellent (<10% strength loss in 2+ years outdoors) | **Much better than ABS** (ABS: yellows/embrittles in months) | Much better (PETG: 20-30% loss in 1-2 years) |

**Anisotropy (Z/XY):** tensile 0.55-0.75, modulus 0.70-0.85, impact 0.45-0.60. Layer bond is very sensitive to enclosure temperature: 75-90% of bulk with a warm enclosure and no fan, 50-65% in a cool enclosure or with fan. Tall parts need the full 50-70 C ambient.

## Design Rules

```
# Typical parameters (literal mm values)
TOLERANCE = 0.4                         # ASA needs more clearance than PLA/PETG
EF_CHAMFER = 0.4                        # ASA elephant foot compensation
SHRINKAGE_FACTOR = 1.007                # 0.7% compensation — calibrate with a 20 mm cube
BASE_CORNER_RADIUS = 3                  # Round base corners to reduce warping stress (larger than ABS's 2 mm)
MIN_WALL = 1.6                          # ASA minimum wall
```

**Walls** (minimum / recommended), thicker than PLA's because of shrinkage stresses: decorative 1.2 / 1.6 mm; light-duty functional 1.6 / 2.0 mm; structural 2.0 / 2.4 mm+; impact-resistant 2.4 / 3.0 mm+. **Minimum wall 1.6 mm** on a 0.4 mm nozzle; below that, warping stress wins over the layer bond.

**Minimum features, 0.4 mm nozzle** (minimum / practical): pin diameter 2.0 / 2.5 mm; hole diameter 1.5 / 2.0 mm; text stroke 0.6 / 1.0 mm; slot width 0.8 / 1.0 mm; emboss or engrave depth 0.4 / 0.6 mm.

**Overhangs and bridges: worse than PLA, similar to ABS**, because the fan stays off. **Keep overhangs to 45° maximum**: 45-50° sags noticeably, past 50° needs support. Bridges under 10 mm good, 10-20 mm fair, over 20 mm need support.

**Infill:** 25-40% gyroid with 4-6 perimeters. Higher infill raises shrinkage stress, so add perimeters rather than infill: 1 perimeter does more than +10% infill.

**Shrinkage (critical for ASA):** 0.4-0.9%, more in XY than in Z, and more at high infill. Scale critical dimensions by `SHRINKAGE_FACTOR` (calibrate with a 20 mm cube) or let the slicer scale 100.5-101%. Holes need +0.3-0.5 mm compensation on functional diameters. Print mating parts on the same plate so they shrink alike.

**Clearances, larger than PLA's because shrinkage varies:** sliding and clearance fits 0.4-0.6 mm per side (+0.2 mm vs PLA); press fit 0.1-0.2 mm (+0.1 mm vs PLA).

**Snap-fits: ASA is good, similar to ABS** (PLA, PETG in brackets): max design strain 3-5% (1.0-1.5%, 5-8%); cantilever L:T 5:1 (10:1, 10:1 to 15:1); max undercut 0.8-1.5 mm (0.3-0.5 mm, 0.5-1.0 mm); root fillet 0.5 mm minimum (1 mm, 0.5 mm); lead-in 30-45°. Print snap features parallel to the layer lines.

### Anti-warping design (warping is ASA's #1 failure, more than ABS on wide flats)

1. **Round base corners more than ABS:** 3 mm minimum, 5-8 mm preferred. Sharp corners concentrate warping stress on ASA even more than on ABS.
2. **Avoid large flat bottoms:** add relief features or a slight concavity, and ribs every 20-30 mm on large flat panels. For a flat cover plate, consider adding a 0.2 mm ribbed back pattern.
3. **Taper cross-section changes** over 5-8 mm to avoid internal stress.
4. **Leave room for a 10-15 mm brim:** no delicate features at the base edges; mouse ears (3-5 mm discs, 1 layer thick) at rectangular corners.
5. **Prefer tall walls to wide flat areas.** A 150 × 150 mm flat ASA panel is a pain; the same 150 × 150 mm as a 50 mm tall box with side relief prints clean.
6. **Keep the enclosure closed for the full print** — opening it halfway through drops the ambient temperature and cracks the part at the current layer.

## Print Orientation

Orient so the primary failure load doesn't pull layers apart (same rule as ABS and PETG), AND minimise large flat bottom surfaces that warp. Tension along the layers (XY), never across (Z); compression is the most forgiving. Impact surfaces parallel to the layer planes. Flat panels vertical where possible. Snap features parallel to the layer lines. For acetone vapor smoothing (same chemistry as ABS), keep cosmetic surfaces accessible.

## Environment and Post-Processing

- **Heat:** excellent: holds its properties to 80-90 C in continuous use. Fine for direct sunlight in a hot climate.
- **UV: ASA's main reason to exist.** 2+ years outdoors with less than 10% strength loss; colour stays true. White, grey and desaturated colours last longest; strong reds and blues shift slowly.
- **Weather:** rain, humidity and thermal cycling are all tolerated. Low water absorption.
- **Chemicals:** resists oils, alkalis, dilute acids, and most automotive fluids (petrol, diesel, coolant) for short exposures. Dissolves in acetone, MEK and chlorinated solvents — same as ABS, which gives acetone vapor smoothing.
- **Acetone vapor smoothing** removes layer lines and dissolves 0.1-0.3 mm of surface (same budget as ABS).
- **Acetone welding** bonds parts close to bulk strength: give mating faces flat overlaps at least 3-5 mm wide.
- **Food contact:** no. ASA is not food-safe.

## When to pick ASA over ABS, PETG or PLA

- **Outdoor use for more than 6 months:** ASA is the only sensible pick of the four. ABS yellows, PLA degrades, PETG fades.
- **Automotive interior (dashboard, under-hood brackets):** ASA holds to 80 C and resists UV behind the windscreen.
- **Enclosure or housing for hot electronics (>50 C):** ASA holds; PLA deforms and PETG softens.
- **Impact + heat together:** ASA beats ABS marginally on impact and ties on heat; it's the better pick when the part will see both.

**Pick ABS instead** when the part will be acetone vapor smoothed for cosmetics and never sees sunlight (ABS is slightly cheaper and smooths just as well).

**Pick PETG instead** when the enclosure isn't available: PETG is the best outdoor filament you can print open-air, even if it only lasts 1-2 years.
