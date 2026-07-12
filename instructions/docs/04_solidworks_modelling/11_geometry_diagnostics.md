# 11 - Geometry Diagnostics

## Overview

Do not wait until the end of the project to check if your surfaces are valid. A surface that is visually attractive but cannot be knitted, offset, or thickened is not production-ready.

---

## Diagnostic Tools

### Curvature Combs
Curvature combs display graphical "spines" on a model surface or curve, representing the magnitude of curvature at various points. The length of each spine is proportional to the curvature.
- Access via the **View > Display** menu, or within the PropertyManager of tools like Loft and Boundary Surface.

**Look for:**
- Sudden spikes or dips in the comb.
- Alternating peaks caused by too many control points.
- Non-zero curvature where a straight transition is expected.
- Abrupt curvature changes at spline joins.

*A smooth comb does not prove the curve is perfect, but a noisy comb guarantees a visible dent in the final 3D print.*

### Zebra Stripes

Zebra Stripes simulate the reflection of long strips of light on a highly polished surface. They are essential for detecting wrinkles or defects that are invisible under standard shading.
- Access via **View > Display > Zebra Stripes**. For documentation, see [SOLIDWORKS Help: Zebra Stripes](https://help.solidworks.com/2025/english/SolidWorks/sldworks/t_viewing_part_zebra_stripes.htm).

**Interpretation:**
- **Contact (G0):** Stripes that break at an edge indicate positional continuity only (a sharp crease or corner).
- **Tangent (G1):** Stripes that meet but change direction sharply indicate tangent continuity (a rounded but noticeable transition).
- **Curvature (G2):** Smooth, flowing stripes that connect seamlessly across the boundary indicate true curvature continuity (a perfect, invisible transition).

### Check Entity and Geometry Analysis
Use **Tools > Evaluate > Check** constantly.

**Check for:**
- Invalid faces or edges.
- Short edges and open surfaces.
- Minimum radius problems.
- Self-intersections.

> [!WARNING]
> Short edges and tiny sliver faces frequently cause downstream failures in Knit, Fillet, Shell, and Thicken operations. Remove the cause rather than blindly increasing the knit tolerance.

---

## Diagnosing Knit Failures

If your surfaces will not knit together, it is usually due to poor boundary management.

**Possible Causes:**
- A real gap exists.
- Edges overlap but are not coincident.
- Trimming created fragmented edges.
- Non-manifold topology would be created.

**Repair Sequence:**
1. Use *Show Open Edges* to locate the problem.
2. Measure the gap.
3. Extend one or both surfaces.
4. Re-trim with a clean common tool (like a plane or a master spline).
5. Replace tiny sliver faces.
6. Knit again.

---

## Diagnosing Thicken or Offset Failures

Thickening creates a 3D offset of your 2D surface skin. It often fails where the offset self-intersects or collapses inside itself.

**Common Causes:**
- Local radius is smaller than the requested thickness (the surface folds in on itself).
- A sharp concave corner closes on itself.
- Narrow channels collapse.
- Neighbouring patches have poor continuity.

**Repair Methods:**
1. Try the opposite thickness direction to verify the surface integrity.
2. Test a smaller thickness (e.g., 0.1mm) to identify the sensitive region.
3. Soften tight internal corners before thickening.
4. Remove degenerate tip faces and thicken the main body, then cap the tip manually.

> [!TIP]
> **Test Early:** Run a temporary `Thicken` feature after the first major patch group. A body that fails thickening at 90% completion is much more expensive to repair than catching the error early.
