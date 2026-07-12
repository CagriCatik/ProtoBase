# 11 - Troubleshooting and Common Mistakes

## Overview

When a CAD model fails to knit, thicken, or print correctly, it is rarely due to a software bug. It is almost always a result of poor curve discipline, inconsistent boundary management, or ignoring printer constraints. This guide covers the most common failures and how to fix them.

---

## Reference and Scaling Problems

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Length is correct but width is wrong | Distorted or inconsistent blueprint. | Choose a controlling source; document the discrepancy; do not stretch the image blindly. |
| Side and top stations do not align | Images use different crop/origins. | Re-register using common landmarks and dimensioned construction lines. |
| Image moves during tracing | Sketch Picture not fixed. | Exit the sketch, right-click, and lock/hide the reference sketch. Never trace inside the picture sketch. |

---

## Curve Problems

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Wavy silhouette | Too many spline points. | Rebuild with fewer points and inspect with the curvature comb. |
| Kink at a curve join | Missing tangent/curvature relation. | Apply relation and adjust handle magnitude. |
| Guide curve rejected by loft | It does not intersect all profiles. | Add a **Pierce** relation between the guide and every profile. |
| Projected curve is distorted | One source sketch is inaccurate. | Simplify and correct both 2D source sketches. |

---

## Loft and Boundary Problems

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Loft twists or folds | Connectors/start points mismatch. | Right-click in the graphics area and "Show All Connectors". Align them to corresponding profile landmarks. |
| Flat spots between stations | Profiles or guides over-constrain shape. | Remove redundant stations or guides; revise curvature. |
| Nose pinches at tip | Degenerate point profile. | Stop the loft before the point. Close the remaining hole with a Fill or Boundary surface. |
| Surface satisfies curves but looks lumpy | Input curves are mathematically noisy. | Fix the 2D master curves before adjusting 3D feature weights. |

---

## Knit and Thicken Problems

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Knit leaves an open edge | Gap or trim mismatch. | Do not increase knit tolerance! Extend both surfaces and re-trim with a common tool. |
| Thicken fails only near the nose | Offset radius collapse. | Increase local radius, reduce thickness, or rebuild the tip manually. |
| Shell succeeds outward but not inward | Concave internal collision. | Use outward direction or create the inner surface manually. |
| Tiny sliver faces appear | Complex intersecting boundaries. | Simplify the trim curve and rebuild a larger, cleaner patch. |

---

## Print and Assembly Problems

| Symptom | Likely cause | Corrective action |
|---|---|---|
| Curved surfaces appear faceted in slicer | Coarse STL tessellation. | Export as STEP, or reduce STL deviation (0.01 mm) and angle tolerance. |
| Thin wall disappears in slicer preview | Wall is below nozzle line-width. | Increase CAD thickness or enable "Detect Thin Walls" / "Arachne" in Bambu Studio. |
| Mating parts fuse or won't assemble | Clearance too small. | Test clearances with a coupon. Account for paint and primer thickness. |
| Holes are undersized | Extrusion/shrinkage/toolpath effect. | Oversize holes in CAD based on a hole coupon, or drill them out post-print. |
| ABS joint no longer fits PLA coupon | Different shrinkage profiles. | Reprint the clearance coupon in the final ABS material profile. |
| Large shell warps or lifts | Stress, material, poor adhesion. | Add structural ribs, use brim/glue, and ensure the P1S enclosure is heated. |
| Ugly support scars on the body | Poor orientation / split strategy. | Reorient or split the CAD model so the visible Class-A surface faces upward. |
