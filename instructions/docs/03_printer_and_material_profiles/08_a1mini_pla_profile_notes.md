# A1 mini PLA Profile Notes

## Use Case

Use this profile for fast PLA prototypes, tolerance coupons, detail components, small mounting brackets, non-structural housings, alignment pins, and test parts.

## CAD Assumptions

| Parameter | Starting Value |
|---|---:|
| Maximum safe part envelope | below 180 x 180 x 180 mm |
| Wall thickness | 1.6-2.0 mm |
| Assembly clearance | 0.25-0.40 mm |
| Pin/hole clearance | 0.20-0.35 mm |
| Minimum detail thickness | 0.8-1.0 mm |

## Slicer Notes

```text
Printer: Bambu Lab A1 mini
Material: PLA
Layer height: 0.16-0.20 mm
Walls: 3
Infill: 10-30%, depending on part
Supports: minimize
Brim: optional for tall or narrow parts
```

!!! warning "Design Warnings"
    - Do not use the open-frame A1 mini as the main printer for large ABS/ASA parts (high warping risk).
    - Design additional split lines if a component must fit within the A1 mini's build envelope.
    - Use it mainly to reduce iteration time by testing small fit coupons before printing large assemblies.
