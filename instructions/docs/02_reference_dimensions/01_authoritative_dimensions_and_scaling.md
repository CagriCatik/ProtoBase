# 01 - Authoritative Dimensions and Scaling

## 1. Purpose
A CAD model is only as accurate as its primary anchor dimensions. If you begin modelling without a clearly defined scale and authoritative reference measurements, parts will inevitably clash or look disproportionate. This guide explains how to establish a robust dimensional foundation.

## 2. Selection of Authoritative Dimensions
Not all dimensions are equally reliable. 

**Primary Dimensions (Highest Confidence):**
- Rigid, structural distances that rarely change between vehicle trims or sub-models.
- Examples: Wheelbase, track width, overall fuselage length, main chassis rail spacing.
- **Rule:** Always use a primary dimension to scale your CAD blueprint images.

**Secondary Dimensions (Moderate Confidence):**
- Measurements subject to ride height, suspension sag, or cosmetic body kits.
- Examples: Overall height, overall width (often includes mirrors which may be excluded in blueprints).

**Derived/Estimated Dimensions (Lowest Confidence):**
- Proportional estimates taken directly by measuring pixels on a photograph.
- **Rule:** Clearly mark these as estimates in your register.

## 3. Scale Calculations
A consistent scale factor is crucial. Standard model scales include:
- **1:5 / 1:8 / 1:10:** Common for RC Cars (e.g., 1:10 Touring or Crawler).
- **1:12 / 1:14:** Common for RC Trucks and heavy machinery.
- **1:24 / 1:32:** Common for static scale models.

### The Scaling Formula
To calculate your target CAD dimension:
```text
Target CAD Dimension = Real-World Dimension / Scale Factor
```
*Example (1:10 Scale):*
- Real Wheelbase: 2650 mm
- Scale Factor: 10
- Target CAD Wheelbase: 265 mm

## 4. Datum Selection and Coordinate Systems
Before modeling, you must define the `[0,0,0]` origin in your CAD system. 

**Common Automotive Datums:**
- X-Axis (Longitudinal): Centreline of the vehicle.
- Y-Axis (Vertical): Ground plane or front axle centreline.
- Z-Axis (Lateral): Front axle centreline.
*Recommendation:* Placing the origin at the front axle centreline, on the ground plane, exactly on the vehicle centreline is the most robust standard.

**Common Aerospace Datums:**
- Origin is often placed at the absolute tip of the nose cone, or at the leading edge of the wing root.

## 5. Cross-Checking Multiple Sources
If you have conflicting dimensions (e.g., a spec sheet says 1850mm width, but a blueprint scales to 1900mm), record the assumption in the [Reference Dimension Register](02_reference_dimension_register.md). Trust primary manufacturer spec sheets over unverified internet drawings.

## 6. Next Steps
Calculate and log all of your target dimensions using the [Reference Dimension Register Template](02_reference_dimension_register.md).
