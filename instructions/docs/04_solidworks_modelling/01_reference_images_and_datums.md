# 01 - Reference Images and Datums

## Overview
Before modeling begins, you must establish an accurate, scaled reference frame. Whether you are modeling an RC aircraft (like the Falcon Eye 1305) or a 1/10 scale RC car, an improperly scaled foundation guarantees that all subsequent parts will not fit together or mount to the chassis.

---

## Setting up Standard Planes

Create your base layout on the three primary planes:
- **Top Plane:** Top-down view (Draufsicht)
- **Right Plane:** Side profile view (Seitenansicht)
- **Front Plane:** Head-on view (Frontansicht)

Ensure all views share a common, unambiguous origin point. For an aircraft, this is often the tip of the nose or propeller axis. For an RC car, the origin is usually the center of the front axle or the exact center of the chassis plate.

---

## Using Sketch Picture

Use `Tools > Sketch Tools > Sketch Picture` to insert your reference blueprints. For official documentation, see [SOLIDWORKS Help: Sketch Picture](https://help.solidworks.com/2023/english/SolidWorks/sldworks/c_Sketch_Picture.htm).

### Scaling the Image
Do not "eyeball" the scale. Use a known, critical dimension:
- **RC Aircraft Example:** A wingspan of 1305mm and a total length of 830mm.
- **RC Car Example:** A standard 1/10 scale wheelbase of 257mm or 260mm.

**Process:**
1. Insert the side view picture on the Right Plane.
2. Draw a construction line starting at the front axle and extending exactly to the rear axle (e.g., 257mm).
3. Scale the Sketch Picture until the wheels in the image exactly align with the ends of this line.
4. Repeat this process for the Top and Front planes using overall width.

### Image Properties
- **Transparency:** Set the image transparency to approximately 50-70% so you can clearly see your sketch lines overlaying the blueprint.
- **Locking:** Once scaled and aligned, completely exit the sketch. Do not add functional CAD lines into the same sketch as the picture, or you risk accidentally shifting the image.
