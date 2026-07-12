# 02 - Reference Image Preparation

## Overview

Blueprint images are not automatically accurate. Before importing them into your CAD environment, you must classify each reference, correct distortions, and prepare the files for clean tracing. A spline that follows every pixel irregularity produces unstable geometry. **Trace design intent, not pixels.**

---

## Evaluate Reference Quality

Classify each reference before trusting it. If references conflict, you must decide which one is the master authority for a given dimension.

### Preferred References

Use references in descending order of reliability:
1. Manufacturer drawings or dimensioned technical illustrations.
2. Engineering drawings with stated scale and orthographic projection.
3. High-resolution blueprint sets from one consistent source.
4. Photographs taken with a long focal length and corrected perspective.
5. Concept art (use only for stylistic interpretation, not dimensioning).

### Detect Perspective Distortion

An orthographic view should have parallel object edges that remain parallel in the image. Suspect perspective distortion when:
- The nearer end is visibly larger than the far end.
- Left and right sides converge in a top or bottom view.
- Wheel or opening shapes differ across nominally symmetric sides.
- The top view appears to show side surfaces.
- A front view reveals an excessive amount of the roof or underside.

> [!WARNING]
> **Do not force incompatible images to agree.** Select one primary reference for proportions (usually the side view) and use others for detail only.

---

## Image Preparation Workflow

Before importing images into SOLIDWORKS, use a photo editor (like Photoshop, GIMP, or Affinity Photo) to prepare them.

1. **Crop Tightly**: Crop each view individually to the exact outermost boundaries of the object. This makes alignment calculations simpler later.
2. **De-skew and Rotate**: Rotate the image so the intended longitudinal datum (the ground line or centerline) is perfectly horizontal/vertical.
3. **Remove Background Clutter**: Remove borders, gridlines, or heavy text annotations that obstruct scaling or tracing.
4. **Retain Known Dimensions**: If there is a scale bar or a known dimension line, leave it in the crop for reference.
5. **Keep Aspect Ratio**: Use equal pixel aspect ratio. Never stretch width independently from height to "fix" an image.
6. **Save as Lightweight Formats**: Avoid repeated JPEG recompression. Save as a clean, high-contrast `.png` or `.jpg`.

---

## Build a Landmark Table

Identify landmarks that are visible in more than one view. This will be critical when aligning your views in 3D space.

| Landmark | Side view | Top view | Front view | Confidence |
|---|---|---|---|---|
| Nose tip | Yes | Yes | Sometimes | High |
| Tail end | Yes | Yes | Sometimes | High |
| Vehicle centreline | Implied | Yes | Yes | High |
| Wheel/landing gear axis | Yes | Yes | Yes | High |
| Wing root leading edge | Yes | Yes | No | High |
| Canopy peak | Yes | Partial | Yes | Medium |
| Intake corner | Yes | Yes | Yes | Medium |
| Decorative line | Yes | Yes | Maybe | Low |

> [!TIP]
> Use **high-confidence** landmarks to align views. Use low-confidence details only after the main form is stable.
