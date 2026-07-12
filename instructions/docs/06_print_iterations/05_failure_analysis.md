# 05 - Failure Analysis

## Project Information
- **Project name:** `[Insert Project Name]`
- **Component:** `[Insert Component Name]`
- **Iteration ID:** `[e.g., ITR-01]`
- **Date:** `[YYYY-MM-DD]`

## Failure Description
*Describe the failure mode in detail. What exactly went wrong?*
> `[e.g., The print detached from the build plate around layer 450 (12 hours into the print). The resulting spaghetti covered the nozzle. The bottom 5mm of the part shows severe corner warping.]`

## Root Cause Analysis (5 Whys)
1. **Why did it fail?** `[e.g., The part detached from the build plate.]`
2. **Why did it detach?** `[e.g., Severe warping forces lifted the corners off the bed.]`
3. **Why was there severe warping?** `[e.g., Printing ABS without an enclosure or brim on a large, flat, dense object.]`
4. **Why was it printed without an enclosure or brim?** `[e.g., Attempted to use the A1 mini (open frame) to test an ABS profile, and forgot to add a 10mm brim in the slicer.]`
5. **Why was the object so dense?** `[e.g., Used 50% grid infill on a 150mm x 150mm baseplate.]`

**Identified Root Cause:** 
`[e.g., Combination of incorrect printer selection (open frame for large ABS), missing adhesion aids (no brim), and excessive infill density causing high shrinkage forces.]`

## Corrective Actions
*What will you change before hitting "Print" again? Remember the Golden Rule: change variables systematically.*

- [ ] **Slicer Action:** `[e.g., Change infill to 15% Gyroid to reduce internal shrinkage stresses.]`
- [ ] **Slicer Action:** `[e.g., Add a 10mm brim with 0.1mm gap.]`
- [ ] **Hardware Action:** `[e.g., Move the print to the enclosed P1S printer and pre-heat the chamber to 45°C.]`
- [ ] **CAD Action:** `[e.g., If warping persists, split the baseplate into two smaller components in CAD to reduce the total shrinking span.]`
