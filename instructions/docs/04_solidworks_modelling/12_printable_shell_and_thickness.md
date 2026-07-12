# 08 - Printable Shell and Thickness

## Overview

A beautifully surfaced model in CAD is useless for 3D printing if it is just a zero-thickness skin. This chapter details how to convert your validated skin into a robust, printable shell optimized for FDM manufacturing.

---

## Knit to Solid vs. Thicken

### Knit to Solid
Use this when your surface set completely encloses a volume. In `Knit Surface`, select **Try to form solid** when available.
- **Advantages:** External and internal boundaries can be controlled independently. Useful for closed aerodynamic forms. Avoids uniform-offset limitations.

### Thicken
Use this when a surface skin should receive a nominal uniform thickness.
- **Advantages:** Fast and associative. Suitable for many body panels. Preserves external shape perfectly when thickening inward.
- **Limitations:** Local offsets can fail in tight corners. A strictly scaled uniform shell may be structurally weak.

### The Hybrid Approach
This is often the best method for printable scale models:
1. Create and validate the external skin.
2. Thicken inward where possible.
3. Add local solid ribs, bosses, joint pads, and reinforcement.
4. Replace problematic thin regions with manually controlled inner geometry.

---

## Wall-Thickness Strategy for a 0.4 mm Nozzle

Published FDM guidance commonly places absolute wall minima around 0.8-1.0 mm, with higher values recommended for structural walls. 

### The 1.8 mm Rule
For a standard 0.4 mm nozzle, the extruded line width is typically around 0.42 to 0.45 mm. A wall thickness of **1.8 mm** is highly recommended as a baseline because it perfectly accommodates four perimeter wall loops without leaving problematic micro-gaps for infill.

When thickening your model, default to **1.8 mm inward**.

### Domain-Specific Example: 1:10 RC Vehicles
When designing scale vehicle bodies, vary the thickness based on structural needs rather than applying a blanket thickness:

| Vehicle Region | CAD Wall Thickness | Notes |
|----------------|-------------------:|-------|
| Roof, Doors, Hood | **1.8 mm** | Prevents warping while saving weight |
| Large Side Panels | **1.8 mm** | Use inner ribs to prevent flexing |
| Fenders & Wheel Arches | **2.0–2.2 mm** | Slightly thicker for impact resistance |
| Bumpers (Front/Rear) | **2.2–2.5 mm** | High impact zones |
| Side Skirts | **2.5–3.0 mm** | Structural rigidity for the lower chassis |
| Front Splitter | **2.5–3.0 mm** | Extremely high impact risk |
| Wing/Spoiler Blade | **2.2–2.5 mm** | Needs stiffness against aerodynamic drag |
| Wing Mounts/Stands | **3.5–4.0 mm** | Must survive rollover impacts |
| Connection Tabs | **2.0–2.5 mm** | Minimum for strong glue/screw joints |
| Screw Bosses | **3.5–5.0 mm** | Accommodates heat-set inserts |

> [!IMPORTANT]
> **Design in extrusion-width multiples:** For a 0.4 mm nozzle, designing walls near 0.8, 1.2, 1.6, 1.8, or 2.0 mm maps predictably to perimeter lines in the slicer. Avoid values like 1.4 mm that force the slicer to calculate tiny infill gaps.

---

## Ribs, Gussets, and Bosses

Use ribs to increase stiffness without making the entire shell excessively thick (e.g., large flat panels like roofs or doors).

### Recommended Rib Dimensions
- **Thickness:** 1.5–1.8 mm (Keep below the adjoining thick wall to prevent sink marks on the visible exterior).
- **Height:** 4.0–6.0 mm.
- **Spacing:** 30–50 mm apart.
- **Root Fillet:** Minimum 1.0 mm to reduce stress concentrators.

### Implementation Rules
- Route ribs along existing body character lines when possible to mask any potential sink marks.
- Avoid placing ribs directly behind transparent windows or highly visible ventilation openings.
- Use triangular gussets near load-bearing bosses.
- Provide tool access for screws.
- Avoid sealed cavities that trap support material.

---

## Holes and Dimensional Compensation

FDM holes almost always print undersized due to extrusion geometry, polygon approximation, material shrinkage, and slicer path placement.

- Vertical holes (aligned with Z-axis) are generally more accurate than horizontal holes.
- Small horizontal holes may need teardrop geometry to print without supports.
- **Precision holes should be drilled or reamed after printing.**
- A CAD oversize of roughly 0.2-0.4 mm is a common starting point, but printer-specific calibration is required.

> [!TIP]
> **Print a Coupon:** Create a hole-ladder coupon with several nominal sizes (e.g., 2.8, 3.0, 3.2, 3.4 mm) before finalising the main body to test how your specific printer handles M3 clearances.

---

## Clearances and Fits

Generic FDM guidance suggests about **0.3 mm clearance per mating side** as a reliable starting point. For precision Bambu printers, tighter values (0.15 - 0.20 mm) often work.

When designing joints, evaluate:
- Free sliding fit vs. light assembly press fit.
- Adhesive gap requirements.
- Removable panel fit.

**Paint, primer, sanding, and ABS shrinkage will consume clearance.** Design the production joint for the finished process, not only the raw print.

---

## Heat-Set Inserts

Printed threads are possible, but heat-set threaded inserts are usually far more robust for repeatedly assembled FDM parts.

**Insert Boss Workflow:**
1. Select the exact insert type and retrieve the supplier drawing.
2. Model the recommended pilot hole diameter as a global variable.
3. Add a surrounding boss with sufficient radial material (typically at least 2mm wall thickness around the insert).
4. Add a lead-in chamfer to help guide the insert.
5. Support the boss with gussets where loaded.
6. Ensure you leave enough depth *below* the insert for the displaced plastic.
