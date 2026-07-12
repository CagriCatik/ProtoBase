# 04 - Cross Sections and Guide Curves

## Overview
Once your Reference Planes (Stations) are positioned, you must draw a 2D profile on each one. However, cross sections alone usually result in a bloated, uncontrolled shape. You must tie them together longitudinally using **Guide Curves**.

---

## 1. Creating Cross Sections
On each station plane, sketch the cross-sectional profile of the body.
- At an aircraft nose, it may be a small circle.
- At an RC car roofline (B-Pillar), it may be a wide, flattened arch.
- At an aircraft tail, it may taper back to a tall oval.

**Best Practice:** Model only half the body (e.g., the right side) to ensure perfect symmetry when mirrored later. If you model the full profile, use centerlines and symmetric relations.

---

## 2. Drawing Guide Curves
A guide curve runs lengthwise down the model, intersecting each cross section. Typical guide curves include:
- **Aircraft:** Top centerline, bottom centerline, left/right maximum width, shoulder lines.
- **RC Cars:** Beltline (door sill level), roof centerline, rocker panel (bottom edge).

Guide curves can be standard 2D sketches (if they exist purely on the Top or Right plane) or 3D Sketches.

---

## 3. The Pierce Relation (Durchstoßpunkt)
For a loft or boundary surface to succeed, the guide curve must physically touch the profile sketch at the exact intersection point. **Coincident** relations are often not enough because they allow the point to slide along the curve. For official documentation, see [SOLIDWORKS Help: Pierce Relation](https://help.solidworks.com/2023/english/SolidWorks/sldworks/t_add_pierce_relation.htm).

**You must use the Pierce Relation:**
1. Edit the sketch of your cross-section profile.
2. Select the point on the profile that should intersect the guide curve.
3. Hold `Ctrl` and select the guide curve itself (not a point on the guide curve, but the curve/spline line).
4. Select **Pierce** from the relations menu.

The sketch point will snap exactly to where the guide curve pierces the current sketch plane. Repeat this for every guide curve intersecting every profile. Without correct Pierce relations, lofts will fail or twist uncontrollably.
