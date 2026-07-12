# 02 - Clean 2D Sketches and Splines

## Overview
Before moving to 3D surface functions, your 2D sketches must be pristine. A poor 2D sketch will propagate ripples and flaws throughout your entire 3D model. 

---

## Fully Defining Sketches
Every sketch in your model must be "Fully Defined" (all lines turn black). Do not leave sketches "Under Defined" (blue lines). 
Use standard constraints:
- Coincident / Midpoint
- Tangent
- Symmetric / Equal
- Horizontal / Vertical
- Dimension (`Smart Dimension`)

---

## Working with Splines

When tracing organic shapes like an aircraft fuselage or vehicle body, Splines are essential. However, poorly managed splines are the primary cause of lumpy surfaces.

### Minimum Control Points
Use the absolute minimum number of spline points necessary to capture the shape. For a sweeping fuselage curve, try to use only a start point, an end point, and one or two control points in the middle.

### Spline Handles
Do not drag spline handles arbitrarily. 
- Use Horizontal or Vertical constraints on spline handles at the symmetry plane to ensure the surface mirrors perfectly without a crease.
- Ensure end points are Tangent or Curvature Continuous to adjoining geometry.

### Analyzing with Curvature Combs
To verify the smoothness of your spline, right-click it and select **Show Curvature Combs** (for more details, see [SOLIDWORKS Help: Curvature Combs](https://help.solidworks.com/2023/english/SolidWorks/sldworks/t_display_curvature_comb.htm)).
- The length of the comb spikes represents the magnitude of curvature.
- A smooth spline will have a smooth, sweeping comb.
- If the comb suddenly spikes, dips, or reverses direction rapidly, your surface will have a visible dent or crease in that location. Adjust your spline handles to smooth the comb graph.
