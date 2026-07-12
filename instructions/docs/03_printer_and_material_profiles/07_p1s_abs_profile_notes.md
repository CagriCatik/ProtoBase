# P1S ABS Profile Notes

## Use Case

Use this profile for functional chassis/structural plates, mounting brackets, motor/electronics bays, high-load linkages, and final parts that require heat and impact resistance.

## CAD Assumptions

| Parameter | Starting Value |
|---|---:|
| Body shell wall thickness | 2.0-2.4 mm |
| Structural wall thickness | 2.4-4.0 mm |
| Assembly clearance | 0.35-0.60 mm |
| Pin/hole clearance | 0.30-0.50 mm |
| Internal fillet radius | 1.5-3.0 mm |
| Screw boss outer diameter | screw diameter x 3.0 |

## Slicer Notes

```text
Printer: Bambu Lab P1S
Material: ABS
Layer height: 0.16-0.20 mm
Walls: 4-5
Infill body shell: 15-25%
Infill structural parts: 40-70%
Brim: recommended for large or flat parts
Enclosure: closed
```

!!! warning "Design Warnings"
    - ABS shrinks more than PLA. Do not reuse PLA clearance values without testing.
    - Avoid large, flat, unreinforced plates.
    - Split long panels into smaller sections if warping occurs.
    - Use internal ribs and flanges to stiffen thin areas.
