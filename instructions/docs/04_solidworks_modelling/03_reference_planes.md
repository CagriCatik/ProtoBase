# 03 - Reference Planes

## Overview
A complex organic shape (like an aircraft fuselage or a sweeping sports car body) cannot be extruded from a single side profile. You must build a network of profiles traversing the length of the model.

---

## Creating Reference Planes
Use `Features > Reference Geometry > Plane` to generate new planes along the length of your model. For documentation, see [SOLIDWORKS Help: Planes](https://help.solidworks.com/2023/english/SolidWorks/sldworks/c_Planes.htm).

You should be comfortable creating planes using various references:
- **Offset Distance:** Parallel to the Front or Right plane at a specific measurement.
- **Through a Point / Normal to Curve:** Necessary when dealing with swept wings or angled bodies.
- **At an Angle:** Used for dihedral wings or angled bulkheads.

---

## Defining Stations
Do not create dozens of planes randomly. Strategically place "Stations" where the geometry naturally changes. For a typical vehicle, 6 to 9 stations are usually optimal.

**RC Aircraft Example:**
- Station A: Nose tip.
- Station B: Forward fuselage.
- Station C: Maximum fuselage width.
- Station D: Wing root.
- Station E: Tail boom.

**RC Car Example:**
- Station A: Front Bumper.
- Station B: Front Axle line (Wheel Arch Center).
- Station C: Windshield base / A-Pillar.
- Station D: Roof Peak (B-Pillar).
- Station E: Rear Axle line.
- Station F: Rear Bumper / Diffuser.

> [!WARNING]
> More cross-sections do not equal a better model. Too many closely packed profiles will cause lofting algorithms to ripple and fight each other. Use the minimum number of stations necessary to control the shape.
