# 12 - Practical Standards and Checklists

## Overview

A complex CAD modelling project requires discipline to prevent costly reworks. This chapter outlines the strict "Stage Gates" you should follow. Do not proceed to the next stage until all items in the current gate are checked off.

---

## Stage Gates

### Gate 1: Reference Gate
Proceed only when:
- [ ] Overall target dimensions are defined.
- [ ] Primary reference source is selected.
- [ ] Orthographic views are cropped and de-skewed.
- [ ] Scale discrepancies between views are documented.
- [ ] Common landmarks are identified across all views.

### Gate 2: Blueprint Alignment Gate
Proceed only when:
- [ ] Each Sketch Picture is scaled from a trustworthy, long dimension.
- [ ] Centreline and longitudinal datums align.
- [ ] At least three cross-view checks pass (e.g. height in Side matches height in Front).
- [ ] Images are locked or hidden in the tree.
- [ ] No perspective image is being treated as exact orthographic geometry.

### Gate 3: Curve Gate
Proceed only when:
- [ ] Silhouettes use minimal, smooth entities (lines, arcs, simple splines).
- [ ] Spline combs contain no unexplained spikes or waves.
- [ ] Station plane locations are deliberately chosen and dimensioned.
- [ ] Profile landmarks correspond between stations.
- [ ] Guide curves have **Pierce** relations to all required profiles.

### Gate 4: Surface Gate
Proceed only when:
- [ ] Primary patches rebuild without warnings.
- [ ] Intended G0/G1/G2 continuity conditions are achieved.
- [ ] Zebra Stripes show acceptable, predictable flow.
- [ ] No unnecessary sliver faces exist.
- [ ] A temporary `Thicken` succeeds in critical regions.

### Gate 5: Solid Gate
Proceed only when:
- [ ] All surfaces `Knit` successfully.
- [ ] Solid body is completely valid.
- [ ] Minimum radius supports the required wall thickness.
- [ ] Shell is watertight.
- [ ] Mirror seam is clean and perfectly merged.
- [ ] `Check Entity` reports no critical faults.

### Gate 6: Manufacturing (DfAM) Gate
Proceed only when:
- [ ] Wall thickness meets the project standard.
- [ ] Overhangs and trapped support regions are addressed.
- [ ] Joints, split lines, and heat-set inserts are fully modelled.
- [ ] Split bodies fit printer envelopes with margin.
- [ ] Assembly direction is physically possible.
- [ ] Printed coupons have confirmed key tolerances and hole sizes.

### Gate 7: Print Gate
Proceed only when:
- [ ] Export units and dimensions are correct in the slicer.
- [ ] The slicer layer preview is complete and flawless.
- [ ] Thin details generate valid toolpaths.
- [ ] Supports are cleanly removable from cosmetic faces.
- [ ] Material profile matches the coupon tests exactly.
- [ ] 3MF project and source CAD revision are securely archived.
