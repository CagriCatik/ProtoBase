# CAD Modeling Checklist

## Reference Setup
- [x] Import orthographic reference views (top, side, front, etc.).
- [ ] Align reference images horizontally and vertically.
- [ ] Scale images to match the target assembly's primary reference dimension (span, length, or width).
- [ ] Position reference images so key pivot points, joints, or datums align with the origin.
- [ ] Lock reference sketch/picture positions and set transparency for usability.

## Master Layout
- [ ] Define the base ground plane or mounting plane.
- [ ] Define center planes of symmetry.
- [ ] Establish primary spatial axes (e.g. pivot axes, linkage centers).
- [ ] Set boundary planes for maximum length, width, and height envelopes.
- [ ] Create layout equations and global variables (e.g., scale, wall thickness, clearances).

## Part & Surface Modeling
- [ ] Draw main silhouette and skeletal curves.
- [ ] Keep sketch splines clean with minimized point counts.
- [ ] Ensure all guide curves physically intersect (pierce) profile sketches.
- [ ] Model complex shapes in patches or sections.
- [ ] Analyze curvatures and transitions (e.g. zebra stripes, curvature combs).
- [ ] Knit surface patches and verify they form watertight solids.
- [ ] Apply uniform shell thickness and check for self-intersections.

## Assembly Integration
- [ ] Isolate separate parts into an assembly structure.
- [ ] Check clearances (0.2 mm - 0.4 mm default) between moving parts.
- [ ] Run Interference Detection checks across the full range of motion.
- [ ] Verify fastener clearance holes are properly sized for FDM tolerances.
- [ ] Add internal fillets/gussets to reinforce high-load stress areas.
- [ ] Align joining interfaces (pins, tabs, lap joints).
