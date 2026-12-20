# Printing Workflow: SolidCraft to Physical Print

Guide users from a finished SolidCraft model to a successful 3D print.

## 1. Export from SolidCraft

Delegate the mesh/project export to SolidCraft's `export` MCP capability (or File > Export in the GUI). See [solidcraft-mcp-reference.md](solidcraft-mcp-reference.md) for the full capability list.

**Format choice:**
- **STL** — Universal compatibility, works with all slicers. One per printable body.
- **3MF (geometry-only)** — Modern alternative, smaller files, recommended for PrusaSlicer / OrcaSlicer / Bambu Studio. Still has no print settings.
- **STEP** — Parametric interchange, for later edits in SolidCraft or any other CAD. Carry this alongside the STL as the archival file.
- **Bambu project 3MF (settings baked in)** — for Bambu Lab printers, generate a `.3mf` that opens in Bambu Studio with all print settings pre-applied, skipping the manual translation in step 4. See [bambu-3mf-export.md](bambu-3mf-export.md).

### Export resolution

SolidCraft's default tessellation is fine for most designs. For models with small curves (threads, text, gears), raise the tessellation deviation parameter on export; a chord deviation of 0.05-0.1 mm gives excellent print quality without excessive file size.

### Common export errors

| Error | Cause | Fix |
|---|---|---|
| Non-manifold geometry | Coincident faces in boolean ops | Use `FUDGE = 0.01 mm` overlap on every cut (SKILL.md Critical Rule 5) |
| Model disappears after subtract | Zero-thickness result | Ensure cutting shapes don't exactly match outer geometry |
| Boolean fails to evaluate | Complex boolean chain with degenerate faces | Break into simpler operations; cache intermediate bodies |
| Angular small features | Tessellation too coarse for small radii | Raise the chord deviation for small features |

## 2. STL Validation

**Check before slicing** — open STL in slicer and look for:
- Missing faces or holes in the mesh
- Inverted normals (inside-out surfaces)
- Non-manifold warnings from slicer

**SolidCraft tip:** run `body_topology` before export. Any non-closed surface, non-manifold edge, or multi-body printable part is a gate failure (SKILL.md §Measurement gate).

### Repair tools (if needed)

| Tool | Platform | Best For |
|---|---|---|
| **PrusaSlicer** (Right-click > Fix through Netfabb) | All | Quick in-workflow fix |
| **Microsoft 3D Builder** | Windows | One-click auto-repair, beginner-friendly |
| **Meshmixer** | Win/Mac | Best all-around: auto + manual repair |
| **MeshLab** | All | Advanced users, scripting, Linux |

**Note:** Well-designed SolidCraft models (using `FUDGE` overlap, no coincident faces, body_topology clean) rarely need repair.

## 3. Slicer Import

All major slicers accept STL via drag-and-drop or Ctrl+I / Cmd+I:
- **PrusaSlicer / OrcaSlicer / Bambu Studio** — STL, 3MF, OBJ, STEP
- **Cura** — STL, 3MF, OBJ (STEP via plugin)

### Slicer Recommendations

| User | Recommended Slicer |
|---|---|
| Beginners / any printer | **Cura** — 1500+ printer profiles, easiest UI |
| Prusa owners / power users | **PrusaSlicer** — three-tier UI (Simple/Advanced/Expert) |
| Bambu Lab owners | **Bambu Studio** or **OrcaSlicer** |
| Calibration-focused users | **OrcaSlicer** — best built-in calibration tools |

## 4. Translate Print Settings to Slicer

> **Bambu Lab users can skip this section.** Generate a settings-baked-in project 3MF ([bambu-3mf-export.md](bambu-3mf-export.md)) and Bambu Studio applies these settings automatically on open.

The print settings in the design notes map directly to slicer settings:

### Setting Mapping

| Design notes field | PrusaSlicer Location | Cura Location |
|---|---|---|
| **Material** | Filament dropdown (top bar) | Material dropdown (top bar) |
| **Layer Height** | Print Settings > Layers and perimeters > Layer height | Quality > Layer Height |
| **Walls / Perimeters** | Print Settings > Layers and perimeters > Perimeters | Shell > Wall Line Count |
| **Infill** (density) | Print Settings > Infill > Fill density | Infill > Infill Density |
| **Infill** (pattern) | Print Settings > Infill > Fill pattern | Infill > Infill Pattern |
| **Supports** | Print Settings > Support material > Generate support | Support > Generate Support |
| **Orientation** | Rotate tool (R key) or right-click > Place on face | Rotate tool (R key) or right-click > Lay flat |

### Infill Pattern Quick Reference

| Pattern | Use Case |
|---|---|
| **Gyroid** | Default for structural parts (best strength-to-weight) |
| **Grid** | General purpose |
| **Triangular** | Maximum strength |
| **Lightning** | Maximum speed, decorative parts |

### Slicer tuning by material

Starting points for the slicer; your filament brand's profile wins where it differs. The material files hold only what changes the geometry. **Always calibrate with a temperature tower for your specific filament brand/color.**

**Temperature**

|  | PLA | PETG | ABS | ASA | TPU 95A |
|---|---|---|---|---|---|
| Nozzle | 200-210 C general; 215-225 max Z-strength (more stringing); 190-200 best overhangs | 240-245 structural (best layer bond); 230-235 detail, overhangs and bridges | 235-245 (start at 240, adjust ±5); 245-250 max Z-strength | 245-260 (start at 250); +5 on the first layer | 220-235 (start at 225); direct drive only |
| First layer | +5 C | +5 C | +5 C | +5 C | +5 C |
| Bed | 50-60 C | 70-85 C | 100-110 C (mandatory) | 100-110 C (mandatory) | 50-60 C |
| Enclosure | not needed | not needed | **required**, 40-60 C ambient | **required**, 50-70 C ambient | not needed |

Layer bond against nozzle temperature: PETG 80-85% at 230 C, 90-95% at 240 C, 95-98% at 250 C (with extreme stringing). ABS 40-60% at 230 C without an enclosure, 55-70% at 240 C without, 70-80% at 235 C with one, 80-90% at 240-250 C with an enclosure and no fan. ASA similar to ABS but shift up ~5-10 C.

**Cooling**: PLA 100% fan, PETG 30-40%, ABS 0%, ASA 0-20%, TPU 50-100%.

| Feature | PLA | PETG | ABS | ASA | TPU |
|---|---|---|---|---|---|
| First layer(s) | 0% | 0%, then 0-20% for layers 2-4 | 0% for the first 3-4 layers | 0% for the first 3-4 layers | 0%, then 30-50% |
| Standard layers | 100% (50-70% only to favour Z-strength over surface) | **30-40%**: more cooling weakens layer adhesion | **0%**: any fan causes warping and delamination | 0-20% | 50-100% |
| Overhangs >45° | 100% | 50-70% | 0-20%: accept droop over cracking | 0-20% | 100% |
| Bridges | 100% | 80-100%, 5-10 C cooler, 20-30 mm/s | 30-50% burst during the bridge only | 30-50% burst | **avoid** — TPU doesn't bridge |
| Small parts | 100% | 50-60% under 20 mm | 10-20% under 15 mm, temporarily | 10-20% under 15 mm | 100% |

**Speed (mm/s)**

| Feature | PLA | PETG | ABS | ASA | TPU 95A |
|---|---|---|---|---|---|
| Walls | 40-70 general | 30-50 (outer 25-40) | outer 30-40, inner 40-50 | outer 30-40, inner 40-50 | 20-30 outer, 25-40 inner |
| Infill |  | 50-80 | 50-60 | 50-60 | 25-40 |
| First layer | 15-20 | 15-20 | 15-25, never over 30 | 15-25 | 15-20 |
| Bridges / overhangs |  | 20-30 / 20-35 | 15-25 | 15-25 | — / 10-15 |
| Travel |  | 150-200 (fast, to cut oozing) |  |  | 80-120 (slow, TPU is elastic) |

- PLA: volumetric flow limit 10-12 mm³/s on a standard hotend; above 100 mm/s, Z-strength drops 10-20%. Layer height 0.16-0.20 mm balances strength and time, 0.10 mm gives the best XY strength and surface (slow), and above 0.28 mm Z-strength suffers.
- PETG: strength against speed is 100% at 30 mm/s, 95% at 50, 88% at 70, 80% at 90.
- ABS: if layers delaminate, slow down in 5 mm/s steps; cracking sounds mid-print mean raise the enclosure and nozzle temperatures at once. For elephant's foot, set the slicer's compensation to -0.1 to -0.2 mm and first-layer flow to 90-95%.
- ASA: same as ABS but hold the enclosure at 60-70 C for tall parts, not 40-60.
- TPU: slow and steady beats everything. No volumetric flow higher than 5-7 mm³/s.

**Retraction (ABS/ASA)**: direct drive 1-2 mm at 30-40 mm/s, Bowden 3-4 mm at 40-50 mm/s; minimum travel 1.0-2.0 mm; optional Z-hop 0.1-0.4 mm. Use combing to cut retractions. **TPU retraction**: 0.5-1.5 mm at 20-25 mm/s (shorter and slower than everything else).

**Drying**

|  | Temperature | Time | Notes |
|---|---|---|---|
| PLA | 45 C, never over 60 | 4-6 h |  |
| PETG | 60-65 C | 4-6 h | Hygroscopic. Strength loss with moisture: 0-5% at 0.05-0.15%, 10-20% at 0.2-0.4% (bubbling, strings), 25-35% at 0.5-0.8%, 40-50% (unusable) over 1% |
| ABS | 80 C | 4-6 h | Store under 15% RH. Wet ABS bubbles and pops, and warps ~30% more |
| ASA | 80 C | 4-6 h | Same hygroscopic behaviour as ABS |
| TPU | 50-55 C | 4-6 h | Very hygroscopic. Wet TPU strings badly and under-extrudes |

### Orientation in Slicer

The design notes specify orientation. To apply in slicer:
- **PrusaSlicer/OrcaSlicer:** Right-click model > Place on face > click the specified face
- **Cura:** Right-click > Lay flat, then rotate if needed
- Verify: primary load paths should be in XY plane (along layers, not across them)

## 5. Preview Validation Checklist

After slicing (PrusaSlicer: F5, then Preview tab; Cura: Preview button), check:

- [ ] **Walls** — Correct thickness, no gaps or missing perimeters
- [ ] **Infill** — Pattern connects to walls, density matches settings
- [ ] **Supports** — Present under overhangs > 45°, not excessive
- [ ] **Bridges** — Spans < 20 mm, anchored on both sides
- [ ] **First layer** — Full coverage, adequate bed contact area
- [ ] **Top surface** — Solid layers complete, no infill showing through
- [ ] **Travel moves** — Enable "Show travels" to check for stringing risk

**Layer-by-layer navigation:** Use Up/Down arrows (single layer), Page Up/Down (10 layers), Home/End (first/last).

### Red Flags

| What You See | Fix |
|---|---|
| Single-line perimeters | Model too thin for nozzle; increase wall count or redesign |
| Gaps between infill and walls | Increase infill/perimeter overlap |
| Floating sections without support | Enable supports, lower overhang angle threshold |
| Infill pattern visible on top | Add more top solid layers |
| Massive support structures | Reorient model or switch to tree supports |

## 6. Pre-Print Checklist

### Printer Preparation
- [ ] Bed leveled at operating temperature (paper test or ABL routine)
- [ ] Z-offset calibrated (first layer not too squished or gapped)
- [ ] Build plate cleaned with IPA (isopropyl alcohol 70%+)
- [ ] Nozzle clean (no burnt filament buildup)

### Material
- [ ] Filament dried if needed ([Drying](#slicer-tuning-by-material))
- [ ] Spool rotates freely, no tangles
- [ ] Enough filament for print + 20% buffer (check slicer estimate)

### Bed Adhesion

| Surface | PLA | PETG | ABS / ASA | TPU |
|---|---|---|---|---|
| **PEI (smooth/textured)** | Excellent, no adhesive needed | Use glue stick as RELEASE agent (PETG bonds too strongly) | Excellent: sticks hot, releases cool | Use glue stick as release agent (bonds strongly) |
| **Glass** | Use glue stick or hairspray | Use glue stick | ABS slurry (ABS dissolved in acetone), glue stick or unscented hairspray | Glue stick |
| **Painter's tape** | Good | Not recommended | Kapton tape instead | Not recommended |

ABS and ASA also want an 8-15 mm brim (8-10 lines on large parts), and a draft shield (a tall skirt that blocks air currents) without a full enclosure.

### Slicer Verification
- [ ] Correct printer and filament profiles selected
- [ ] Print settings match the design notes
- [ ] Preview checked (no red flags)
- [ ] Orientation matches the design notes recommendation

### First Layer Settings (for best adhesion)
- First layer speed: 15-20 mm/s
- First layer height: 0.24 mm (60% of 0.4 mm nozzle)
- Fan: OFF for first layer
- First layer temp: +5-10 C above normal

## 7. Calibration (One-Time Per Filament)

Before printing critical parts with a new filament, run these calibrations:

### Temperature Tower
1. Print temperature tower model (available on Printables)
2. Configure temperature changes per section (OrcaSlicer has this built-in under Calibration menu)
3. Evaluate each section for: layer adhesion, surface finish, stringing, bridging
4. Save optimal temperature in a filament profile

### Flow Rate Calibration
1. Print single-wall cube (1 perimeter, 0% infill, 0 top layers)
2. Measure wall thickness with calipers at 6-10 points
3. Calculate: `New Flow = Current Flow × (Nozzle Diameter / Measured Thickness)`
4. Save per-filament (OrcaSlicer has built-in flow calibration under Calibration menu)

## Remind Users

After generating a model, include these steps:
1. Review the measurement gate's PASS line (SKILL.md §Measurement gate)
2. Export STL / 3MF from SolidCraft (`export` MCP tool)
3. On a Bambu Lab printer, run `make-bambu-3mf.py --mesh model.stl` ([bambu-3mf-export.md](bambu-3mf-export.md))
4. Import into slicer, apply the design notes' print settings (or open the Bambu project 3MF)
5. Check slicer preview (walls, supports, first layer)
6. Run pre-print checklist
7. Print!
