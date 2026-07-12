# 10 - Mechanical Cutouts

## Overview
Once the aerodynamic or vehicle volume is complete, you must slice out the mechanical and control surfaces (e.g., aircraft ailerons/elevators, or RC car doors/hoods/suspension cutouts). 

---

## 1. Splitting the Body

Do not try to model an aileron or a car door as a completely separate loft. Model the body as a whole, then cut it.

### The Split Line Feature Workflow
The `Split Line` tool projects a sketch onto faces to create split edges without removing material. See [SOLIDWORKS Help: Split Line](https://help.solidworks.com/2023/english/SolidWorks/sldworks/t_split_lines.htm).

1. Create a sketch on the Top Plane (for ailerons/hoods) or Right Plane (for doors).
2. Draw the exact outline of the cutout.
3. Use `Insert > Curve > Split Line` if working with surfaces to subdivide the face.
4. Alternatively, use `Insert > Features > Split` if working with a solid body.
5. In the Split property manager, select **Consume Cut Bodies** if you only want to leave a gap (like an open wheel well), or save the cut body as a separate component to become the actual moving part (like a door or aileron).

---

## 2. Modeling the Hinge Gap
A raw split leaves a 0.0mm gap, which is impossible to 3D print as separate moving assemblies.

1. Once the aileron/door is a separate body, use `Insert > Face > Move` or standard Cut-Extrudes to offset the mating faces by your printer's tolerance margin (e.g., a 0.5 mm gap).
2. Model a rounded leading edge on the moving part and a corresponding concave pocket in the main body to form a clean aerodynamic hinge gap.
3. Add a physical hinge pin channel (e.g., a 2.0 mm hole running through both bodies) to accept a piece of carbon fiber rod or steel wire as the pivot axis.

> [!WARNING]
> Keep the design simple at first. Use a basic Extruded Cut to separate the part to verify dimensions and 3D printability. You can always add complex internal hinge pockets later.
