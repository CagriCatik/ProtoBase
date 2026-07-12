# 01 - Physical Prototyping Process

## 1. Purpose
This document outlines the methodology for treating 3D printing as a controlled manufacturing experiment rather than a random trial-and-error process.

## 2. The Golden Rule: Only Change One Variable
If a print fails or a tolerance is too tight, **do not change the CAD file and the slicer settings simultaneously.**
- If you increase the CAD hole size by 0.2mm AND decrease your slicer flow rate by 5%, you will not know which variable fixed the issue.
- Formulate a hypothesis, change one variable, test, and document.

## 3. Iteration Numbering and CAD Revisions
Every print must trace back to a specific CAD revision.
- If you print `Front_Bumper_R01.stl` and the mounting holes are too tight, your next iteration must be saved as `Front_Bumper_R02.stl`.
- Never overwrite the `R01` STL file. Storage is cheap; lost design history is expensive.

## 4. Test Coupons and Partial Printing
Do not print a 15-hour part just to test a new joint or hole clearance. 
- Use the **Cut** tool in your slicer (or split the body in CAD) to print only the 10mm section containing the joint.
- Use these partial prints to validate your tolerances before committing to the full print.

## 5. Required Documentation
For every physical print, you must record the results using the templates in this directory. 
- Use the [Print Iteration Report](02_print_iteration_report.md) for general logging.
- Use the [Failure Analysis Template](05_failure_analysis.md) when a print catastrophically fails (e.g., severe warping, delamination, or spaghetti).

## 6. Slicer Profile Recording
Once an iteration successfully passes all physical tests, copy the slicer settings used into the `03_printer_and_material_profiles` directory so the success can be repeated.
