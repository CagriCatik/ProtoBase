# 01 - Blueprint Acquisition and Evaluation

## 1. Purpose
The quality of your CAD surface model depends entirely on the quality of your underlying reference images. This guide covers how to source, evaluate, and validate blueprints and reference images for CAD reconstruction.

## 2. Required Orthographic Views
To build an accurate 3D model, you must acquire at least the primary orthographic views:
- **Top View:** Defines widths and lengths.
- **Side View (Left or Right):** Defines heights and lengths.
- **Front View:** Defines heights and widths.
- **Rear View:** Essential for resolving complex tail/backend geometry.

If a view is missing, you must rely on symmetry or photographic reconstruction to estimate the geometry.

## 3. Blueprint Image Quality

### Perspective vs. True Orthographic
A common mistake is treating a photograph taken from a distance as a true orthographic view.
- **True Orthographic:** Rays of light are parallel. Dimensions are consistent regardless of depth. Official manufacturer line-drawings are usually orthographic.
- **Perspective Distortion:** Elements closer to the camera appear larger. A telephoto lens (e.g., 200mm+) reduces perspective distortion, while a wide-angle lens (e.g., 24mm) exaggerates it.

> [!WARNING]
> Never trace a perspective photo as if it were orthographic without explicitly understanding that the depths will be distorted.

### Symmetry Verification
Always check if the blueprint is symmetrical. Hand-drawn blueprints or scanned pages from old manuals are often skewed.
**Verification Method:**
Draw a straight centreline down the middle of the Top or Front view. Check if the left edge perfectly mirrors the right edge at various stations. If not, pick the most accurate side and model only that half, mirroring it at the end of your CAD workflow.

### Resolution and Noise
Save images at a medium-high resolution (e.g., 1080p to 4K) so small text or layout lines remain legible when zooming in on CAD sketches. Avoid heavy JPEG compression artifacts which make edge detection ambiguous.

## 4. Legal and Licensing Considerations
When sourcing blueprints online:
- Verify the copyright status of the drawing.
- Blueprints from forums, fan sites, or aggregators (e.g., The-Blueprints.com) may be watermarked or restricted for commercial use.
- Always record the source URL and author in the [Blueprint Assessment Template](03_blueprint_assessment_template.md).

## 5. Domain-Specific Considerations

| Domain | Blueprint Challenges |
|---|---|
| **Vehicles (Cars/Trucks)** | Stance/suspension sag can alter heights in blueprints. Wheel arch centres are critical anchor points. |
| **Aircraft / Drones** | Dihedral (wing upward angle) and sweep angles are often poorly represented in generic side views. Use the root chord as the main anchor. |
| **Enclosures / Mechanical** | Draft angles for injection molding may be drawn as straight lines. Verify with calipers if you possess the physical part. |

## 6. Next Steps
Once you have acquired and evaluated your raw images, proceed to [02_image_preparation_and_alignment.md](02_image_preparation_and_alignment.md) to process them for CAD import.
