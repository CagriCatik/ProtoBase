# 05 - Loft vs. Boundary Surface

## Overview
With your cross-sections and guide curves prepared, it is time to generate the 3D surface. In SOLIDWORKS, you have two primary options for generating complex organic geometry: **Lofted Surface** and **Boundary Surface**. 

---

## Lofted Surface (Aufsatz/Basis-Loft)

A Loft creates a shape that transitions between multiple profiles while being pulled toward guide curves. See [SOLIDWORKS Help: Lofts](https://help.solidworks.com/2023/english/SolidWorks/sldworks/c_Lofts.htm).

- **Primary Use:** General transitions between basic profiles, first-pass solid bodies.
- **Strengths:** Ease of use, simple to set up for basic transitions, automatic section addition.
- **Limitations:** Limited to tangency continuity at start/end profiles. It generally provides less control over high-end curvature continuity compared to the Boundary tool.

## Boundary Surface (Begrenzungsoberfläche)

A Boundary Surface relies on a different mathematical approach, offering superior control over surface continuity. See [SOLIDWORKS Help: Boundary Surface](https://help.solidworks.com/2023/english/SolidWorks/sldworks/c_boundary_surface.htm).

- **Primary Use:** High-quality surfacing requiring precise, aesthetic continuity (Class-A surfacing for sports cars or aerodynamic aircraft).
- **Strengths:** 
  - Direction 1 and Direction 2 curves are fully interchangeable (unlike Loft's strict Profile vs. Guide Curve hierarchy).
  - You can enforce **Curvature to Face** continuity, not just tangency, on all sides of the surface.
- **Limitations:** Can be overly complex for simple blocky shapes.

> [!TIP]
> **Recommendation:** For aircraft fuselages and automotive bodies where aerodynamics and smooth highlight reflections matter, the **Boundary Surface** is usually the preferred choice.

---

## The Surface Construction Strategy

Do not try to build the entire fuselage as one massive solid block in a single loft. The software will often twist the resulting faces.

**Follow this sequence:**
1. Generate the top half of the fuselage using a Boundary Surface.
2. Generate the bottom half using a separate Boundary Surface.
3. Trim surfaces where they overlap or intersect.
4. Knit the surfaces together into a single, water-tight skin (covered in the next chapter).
