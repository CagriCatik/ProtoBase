# 01 - Printer Capabilities

## 1. Purpose
Every 3D printer in your fleet has unique capabilities, constraints, and operational limitations. This document outlines how to evaluate and classify your hardware to assign it to the correct manufacturing tasks.

## 2. Hardware Classification

### Enclosed CoreXY Printers (e.g., Bambu Lab P1S / X1C)
- **Primary Use:** High-temperature, high-strength functional parts (ABS, ASA, PC, PA-CF).
- **Constraints:** Extended prints in PLA may suffer from heat creep and clogging if the chamber doors/lid are not opened. The verified maximum build volume for the Bambu Lab P1S is 256 × 256 × 256 mm³.[bambu-p1s-specs](https://bambulab.com/en/p1/tech-specs)
- **Strengths:** High speed, enclosed thermal environment prevents warping in large technical parts.



### Open-Frame Bed Slingers (e.g., Bambu Lab A1 / A1 mini)
- **Primary Use:** Rapid prototyping, PLA cosmetic parts, TPU flexible components.
- **Constraints:** Cannot print large high-shrinkage materials (ABS/ASA) due to rapid ambient cooling causing severe warping and layer separation. Moving Y-axis bed can cause ringing on tall, thin parts.
- **Strengths:** Excellent accessibility, high reliability for standard filaments.

## 3. Toolhead and Nozzle Considerations

### Nozzle Material
- **Brass:** Standard, high thermal conductivity. Use for PLA, PETG, ABS. Will be destroyed instantly by carbon/glass-filled materials.
- **Hardened Steel:** Essential for CF (Carbon Fiber), GF (Glass Fiber), or glow-in-the-dark filaments. Has lower thermal conductivity; may require a +5°C to +10°C bump in hotend temperature compared to brass.

### Nozzle Diameter
- **0.2 mm:** Miniatures, extremely fine text, precision gears. Takes 4x longer to print than 0.4mm.
- **0.4 mm:** The standard balance of speed and detail. Recommended for 90% of CAD-to-print projects.
- **0.6 mm+:** Large structural frames, vases, rapid iteration of massive parts. Noticeable loss in sharp corner fidelity.

## 4. Maintenance Tracking
Ensure you log hardware changes. A worn nozzle will cause dimension creep, changing your meticulously calculated CAD tolerances from a perfect fit to a loose rattle.
