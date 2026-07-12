# P1S PLA Profile Notes

## Use Case

Use this profile for large cosmetic prototypes, final visual outer housings, covers, and visible shell components.

## CAD Assumptions

| Parameter | Starting Value |
|---|---:|
| Wall thickness | 1.8-2.2 mm |
| Assembly clearance | 0.25-0.40 mm |
| Pin/hole clearance | 0.20-0.35 mm |
| Minimum visible detail | 0.8-1.0 mm |
| Screw boss outer diameter | screw diameter x 2.5-3.0 |

## Slicer Notes

```text
Printer: Bambu Lab P1S
Material: PLA
Layer height: 0.16-0.20 mm
Walls: 3-4
Infill body shell: 10-20%
Supports: minimize on visible surfaces
Seam: place on hidden edges or panel/seam lines
```

!!! warning "Design Warnings"
    - Do not overheat PLA in the enclosed chamber (danger of heat creep clogging).
    - For long PLA prints, open the chamber door or lid per manufacturer recommendation.
    - Avoid very thin large flat panels; use internal reinforcing lips or ribs.
