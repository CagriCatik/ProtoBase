# ProtoBase

Welcome to your domain-agnostic CAD fabrication project documentation — a structured guide to modeling, scaling, assembly-driven CAD architecture, checklists, and 3D component previews.

## Project Overview

This repository is organized to document and track the design-to-fabrication process:

- **Blueprint-Driven Design** - Reference blueprints and calculations for scaling and positioning.
- **Manufacturing First** - Material properties and printer limits are defined before CAD begins.
- **Structured CAD Architecture** - Clean separation of source parts/assemblies and exported fabrication files.
- **Interactive 3D Previews** - In-browser STL component inspection powered by Three.js.

## Documentation Chapters

### [01 · Blueprints](01_blueprints/00_overview.md)
Reference blueprints, drawings, and sketches in background formats for CAD sketching.

### [02 · Reference Dimensions](02_reference_dimensions/00_overview.md)
Real-world dimensions and model scale calculations used to validate the CAD model.

### [03 · Printer and Material Profiles](03_printer_and_material_profiles/00_overview.md)
Printer-specific capabilities, material properties, slicer settings, and measured tolerance results. Defined early to constrain CAD design.

### [04 · SolidWorks Modelling](04_solidworks_modelling/00_overview.md)
The core step-by-step CAD build guide, from project setup to surfacing, shell creation, and final export.

### [05 · Checklists](05_checklists/00_overview.md)
Verification checklists and stage gates to run before committing to a print.

### [06 · Print Iterations](06_print_iterations/00_overview.md)
Log templates for tracking test prints, dimensional inspections, and final manufacturing releases.

## 3D Component Previews

Interactive, in-browser previews of exported STL parts — drag to rotate, scroll to zoom. Source STL files live under `assets/stls/`.

- [Interactive 3D Component Previews](previews/body_shell.md)

## Getting Help

For questions or issues:

1. Check the [04 · SolidWorks Modelling](04_solidworks_modelling/00_overview.md) chapters for the full CAD workflow.
2. Consult [03 · Printer and Material Profiles](03_printer_and_material_profiles/00_overview.md) for printer-specific limits.
3. Review the [05 · Checklists](05_checklists/00_overview.md) before committing to a final print.

---

**Version:** 2.0
