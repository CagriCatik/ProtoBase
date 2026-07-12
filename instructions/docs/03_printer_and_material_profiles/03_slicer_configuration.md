# 03 - Slicer Configuration

## 1. Purpose
This document provides best practices for translating your CAD intent into slicer settings, ensuring maximum strength and optimal surface finish.

## 2. Wall Count (Perimeters) vs. Infill
For structural strength, increasing the number of walls is vastly superior to increasing infill density.
- **Standard cosmetic part:** 2-3 walls, 10% infill.
- **Heavy structural part:** 4-6 walls, 20-40% infill.
- **Infill Pattern:** Avoid crossing infills (like Grid) as the nozzle drags across the intersection, causing vibration and potential print failure. Use **Gyroid** or **Cubic** for structural rigidity in all directions without crossover collisions.

## 3. Layer Height and Extrusion Width
- **0.20 mm Layer Height:** The standard for 0.4mm nozzles. Fast and strong.
- **0.12 - 0.16 mm Layer Height:** Slower, but significantly improves the resolution of shallow slopes (reduces "stair-stepping" on vehicle roofs or aircraft wings).
- **Extrusion Width:** Often slightly wider than the nozzle (e.g., 0.42mm for a 0.4mm nozzle) to improve layer adhesion.

## 4. Seam Placement
The Z-seam is the microscopic scar where the nozzle starts and stops on an outer perimeter.
- **CAD Strategy:** Design sharp interior corners or panel lines where the slicer can hide the seam.
- **Slicer Strategy:** Manually paint the seam on the back, bottom, or hidden mating faces of the model. Never leave it on "Random" for cosmetic parts, as it produces a "zits" effect across the surface.

## 5. Support Structures
Supports leave scars. Avoid them via CAD design (DfAM) if possible.
- **Tree/Organic Supports:** Excellent for complex models. They use less material and are easier to remove than traditional grid supports.
- **Support Interface Layers:** If using a dual-extrusion system (like AMS/MMU), use a support interface material (e.g., PETG as an interface for PLA) with a 0.0mm Z-distance. This allows the support to snap off perfectly clean, leaving a flawless underside. If using the same material, a 0.2mm Z-distance is standard.
