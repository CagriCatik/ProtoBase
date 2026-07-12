# 05 - Validation and Export

## 1. Purpose
Before taking a CAD model to the slicer, it must be validated for geometric errors. A model with microscopic gaps or self-intersections will fail to slice correctly or result in weak prints.

## 2. Validation Checks in SOLIDWORKS

### Check Entity
Run `Tools > Evaluate > Check`. Select all solid and surface bodies.
Ensure there are no:
- Invalid faces
- Invalid edges
- Short edges (which crash the STL exporter)
- Self-intersections

### Interference Detection
If you are working in a `.SLDASM` assembly:
Run `Tools > Evaluate > Interference Detection`. Ensure that parts do not physically overlap, unless explicitly designed to do so (e.g., an intentional press-fit that you know will deform).

### Geometry Diagnostics
- **Zebra Stripes:** Turn on Zebra Stripes to check surface continuity (G1/G2).
- **Curvature Combs:** Ensure splines do not have wild oscillations before you thicken.
- **Section Views:** Drag a section view through complex joints to ensure your tongue-and-groove or alignment pins actually have the modeled clearance gap.

## 3. Export Strategy

Maintain three distinct deliverables:

1. **STEP (.step):** The exact B-rep geometry archive. Never tessellated. This is your master backup.
2. **3MF (.3mf):** Your Bambu Studio print project file holding slicer settings.
3. **STL (.stl):** The universal triangle mesh format. 

### STL Export Settings
In SOLIDWORKS, go to `Save As > STL > Options`.
- Format: **Binary** (ASCII is unnecessarily large).
- Units: **Millimeters** (Critical).
- Resolution: **Custom**
  - Deviation Tolerance: `~0.01 mm`
  - Angle Tolerance: `~5 degrees`

*Note: Pushing deviation below 0.01mm will result in massive 100MB+ files without any tangible increase in print quality on a 0.4mm nozzle.*

## 4. Next Steps
Once your validated geometries are exported, consult your Checklists (`05_checklists`) and then move on to Slicer setup in the [03_printer_and_material_profiles](../03_printer_and_material_profiles/00_overview.md) section.
# 10 - Exporting, Slicing, and Validation

## Overview

A perfect CAD model is useless if it is exported incorrectly. This chapter covers the recommended export strategy for SOLIDWORKS, the Bambu Studio slicer workflow, and why printing small test coupons is mandatory.

---

## Export Formats and Settings

Maintain three distinct deliverables for any serious 3D printing project:

1. **STEP:** Exact neutral geometry archive. Preserves exact B-rep geometry without tessellation.
2. **3MF:** Prepared Bambu Studio print project. Stores multiple parts, positions, and print settings.
3. **STL:** Compatibility fallback or per-body distribution.

> [!WARNING]
> **Do not treat the 3MF file as your authoritative CAD master.** Always keep the SOLIDWORKS `.SLDPRT` files and a neutral STEP export safe.

### STL Tessellation Settings

If you must export as STL, SOLIDWORKS provides deviation and angle controls. Lower deviation values produce finer tessellation but larger files.

**High-Quality Starting Range:**
```text
Format: Binary (Always use Binary over ASCII)
Deviation: 0.01-0.03 mm
Angle tolerance: 3-5 degrees
Units: Millimetres
```

**Post-Export Inspection:**
After exporting, open the STL and inspect highly curved areas (canopy, wheel arches, fillets). If you see visible polygon bands, your tessellation is too coarse, or your CAD surface itself is wavy.

---

## Bambu Studio Workflow

1. Select the exact printer profile: **P1S** or **A1 mini**.
2. Select the correct nozzle diameter (typically 0.4mm).
3. Import your STEP or 3MF file.
4. **Confirm dimensions:** Check that the model imported in millimeters, not inches.
5. Orient the part to minimise supports on cosmetic faces and maximise strength along layer lines.
6. Generate supports *only* after considering a better orientation.
7. Slice the model.
8. **Inspect the Layer Preview:** Scrub through the preview from bottom to top.

### Critical Layer-Preview Checks
The sliced toolpath, not the CAD viewport, is the final manufacturing truth. Inspect for:
- Missing thin walls.
- Unsupported islands or bridges starting in mid-air.
- Seam placement (put seams on corners or hidden edges).
- Holes closed by the toolpath.
- Excessive support structures on Class-A cosmetic surfaces.

---

## Material Considerations (P1S vs A1 Mini)

| Characteristic | PLA (A1 mini & P1S) | ABS (P1S only) |
|---|---|---|
| Printing ease | Easier | More demanding |
| Warping | Lower | Higher |
| Enclosure need | Usually not required | Strongly beneficial (P1S) |
| Heat resistance | Lower | Higher |
| Sanding/finishing | Good | Good; vapour smoothing possible |

Do not use PLA coupon results as the final tolerance truth for ABS assemblies. ABS shrinks differently.

---

## Test Coupons: Why They Are Mandatory

Generic design guides cannot account for your specific filament brand, moisture content, nozzle wear, or slicer version. **A 20-minute coupon print can prevent a failed multi-day body print.**

### Recommended Coupon Set
1. **Wall Coupon:** Print walls at 0.8, 1.2, 1.6, 2.0 mm to evaluate rigidity and light transmission.
2. **Clearance Ladder:** Test male/female fits at 0.15, 0.20, 0.25, 0.30 mm per side.
3. **Hole Ladder:** Include vertical and horizontal holes around your target hardware sizes.
4. **Insert-Boss Coupon:** Test pilot diameters with the exact heat-set insert you purchased.
5. **Joint Coupon:** Print a short section of your tongue-and-groove joint to test the fit.
6. **Adhesive and Finish Coupon:** Test your primer build thickness, sanding method, and how paint affects your clearances.
