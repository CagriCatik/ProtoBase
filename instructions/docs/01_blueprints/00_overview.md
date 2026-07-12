# 00 - Blueprints Overview

## Purpose
The `01_blueprints` directory is the starting point of the CAD-to-3D-print workflow. It stores your background reference sheets, sketches, and canvases that serve as the foundation for the master CAD layout.

## Required Inputs
- Reference images (photos, official manufacturer blueprints, or hand-drawn sketches).
- Known real-world anchor dimensions (e.g., wheelbase, wingspan, or overall length).

## Expected Outputs
- Evaluated, cropped, and aligned orthographic images (Top, Front, Side, Rear).
- A documented assessment of blueprint confidence and known distortion risks.
- A collection of background reference files ready for import into the `04_solidworks_modelling` stage.

## Recommended Reading Order
1. [Blueprint Acquisition and Evaluation](01_blueprint_acquisition_and_evaluation.md)
2. [Image Preparation and Alignment](02_image_preparation_and_alignment.md)

## Reusable Templates
- [Blueprint Assessment Template](03_blueprint_assessment_template.md)

## Next Workflow Stage
Once you have collected, prepared, and validated your blueprints in this stage, proceed to [02_reference_dimensions](../02_reference_dimensions/00_overview.md) to log your authoritative scaling dimensions.
