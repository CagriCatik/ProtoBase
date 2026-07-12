# 09 - Lofting Appendages and Spoilers

## Overview
Once the Root profiles, Tip profiles, and angles are configured, you can generate the aerodynamic surface. This applies equally to aircraft wings, wingtips, car splitters, and rear spoilers.

---

## 1. Generating the Main Surface

Do not attempt to loft an entire wing (including the upturned wingtip) or an entire rear spoiler (including the endplates) in a single feature. This will almost always result in twisted geometry or collapsed surfaces.

### The Boundary Surface Approach
1. Draw a Leading Edge (Vorderkante) guide curve connecting the nose of the Root profile to the nose of the Tip profile.
2. Draw a Trailing Edge (Hinterkante) guide curve.
3. Apply **Pierce** relations between these guide curves and the profiles.
4. Use `Insert > Surface > Boundary Surface`.
5. Select the Root and Tip profiles as Direction 1.
6. Select the Leading and Trailing edge curves as Direction 2.

> [!TIP]
> **Mid-Span Profiles:** If the span is extremely long (like a high-aspect-ratio glider wing or a wide car spoiler), the software might collapse the surface slightly in the middle. If this happens, add a third, intermediate profile halfway down the span to enforce the shape.

---

## 2. Modeling Wingtips and Spoiler Endplates

The extreme ends of the appendage must be modeled as separate surface patches and then knitted to the main body.

1. Create a new reference plane angled appropriately for the winglet or endplate.
2. Sketch the final, smaller tip profile on this plane.
3. Draw smooth, sweeping 3D guide curves from the main body's Tip profile to this new extremity profile.
4. Ensure the 3D guide curves are **Tangent** or **Curvature Continuous** to the main body's leading and trailing edges.
5. Create a new Boundary Surface. In the property manager, select the edge of the main appendage and set the boundary condition to **Tangent to Face**. This ensures a smooth, seamless transition from the flat wing/spoiler into the swept winglet/endplate.
6. Use `Knit Surface` to merge the patches together.
