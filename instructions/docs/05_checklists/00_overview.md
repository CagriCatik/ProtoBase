# 00 - Checklists Overview

## Purpose
The `05_checklists` directory provides absolute verification stage-gates. Do not proceed to the next major phase of a project without clearing the relevant checklist. This prevents expensive failures late in the prototyping or manufacturing phase.

## Required Inputs
- A completed or partially completed CAD design.
- The intended printer and material selection.

## Expected Outputs
- Confidence that the CAD model is manifold, structurally sound, and printable.
- Reduced failure rates and iteration loops.

## Recommended Reading Order
Use the checklists precisely when you reach the corresponding phase of your project:

1. **[SolidWorks Modeling Checklist](03_solidworks_modeling_checklist.md)**
   *Run this before exporting any STEP/STL files.*
2. **[Printer and Material Decision Checklist](02_printer_material_decision_checklist.md)**
   *Run this before slicing the files to ensure you selected the correct filament for the application.*
3. **[3D Printing Checklist](01_3d_printing_checklist.md)**
   *Run this immediately before hitting "Send to Printer".*

## Next Workflow Stage
Once your files pass the checklists and your print is running, prepare to document your physical testing in the [06_print_iterations](../06_print_iterations/00_overview.md) directory.
