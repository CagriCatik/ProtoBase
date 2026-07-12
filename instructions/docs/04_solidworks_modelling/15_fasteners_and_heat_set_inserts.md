# 10 - Fasteners and Heat-Set Inserts

## Overview
Brass heat-set inserts provide robust, reusable mechanical joints for 3D printed assemblies. They are ideal for vehicle chassis mounts, bumpers, spoilers, and interior modules. For most 1:10 scale applications, **M3** is the standard size.

---

## 1. Hardware Selection

When purchasing heat-set inserts, ensure they are:
- Made of brass.
- Externally knurled for maximum pull-out resistance.
- Specifically designed for thermoplastics/3D printing.
- Feature a conical lead-in section.

**Standard M3 Insert Specs:**
- Internal Thread: M3
- Outer Diameter (OD): ~4.5–5.0 mm
- Length: ~4.0–6.0 mm

> [!CAUTION]
> Always measure your physical inserts with calipers before designing the CAD bosses. Dimensions vary significantly between manufacturers.

---

## 2. Recommended Screw Boss Dimensions

You cannot press a heat-set insert directly into a standard 1.8mm body shell; the shell is too thin. You must design a reinforced screw boss (Schraubdom).

**Starting Parameters for a ~4.6mm OD x 5.0mm Length M3 Insert:**
| Feature | Recommended Value |
|---------|------------------:|
| **Hole Diameter** | 4.0–4.2 mm |
| **Hole Depth** | 5.5–6.0 mm |
| **Outer Boss Diameter** | 8.0–10.0 mm |
| **Total Boss Height** | 7.0–8.0 mm |
| **Floor Thickness under Insert** | 1.5–2.0 mm |
| **Lead-in Chamfer** | 0.4 mm x 45° |
| **Root Fillet (Base)** | 1.5–2.5 mm |
| **Support Rib Thickness** | 1.6–2.0 mm |

---

## 3. SolidWorks Modeling Workflow

### Step 1: Position the Boss
Identify a flat or gently curved interior region. Avoid placing bosses directly behind thin, visible exterior surfaces where shrinkage sink marks could occur.

### Step 2: Extrude the Boss (Aufsatz)
1. Sketch a **9.0 mm** circle on the inner surface.
2. Extrude it to a height of **7.0 mm**.
3. Ensure "Merge Result" is checked to combine it with the main body.

### Step 3: Cut the Hole (Schnitt)
1. Sketch a **4.1 mm** concentric circle on top of the boss.
2. Use **Extruded Cut** to a depth of **5.5 mm**.
3. *Do not use a Through All cut* unless the screw specifically needs to pass entirely through the body. Leave ~1.5mm of floor beneath the insert.

### Step 4: Add the Lead-in Chamfer
Apply a **0.4 mm x 45°** chamfer to the top edge of the hole. This helps center the brass insert straight before melting begins.

### Step 5: Add Root Fillets
Apply a **1.5–2.5 mm** fillet to the base of the boss where it meets the shell. A sharp 90-degree corner here acts as a stress concentrator and will easily snap off under load.

### Step 6: Add Support Ribs
A solitary cylindrical boss is prone to breaking off. Support it with 2 to 4 triangular ribs connecting the boss to the main shell.
- Rib Thickness: 1.6–2.0 mm
- Rib Height: 4.0–7.0 mm
- Ensure the rib roots are also filleted (min 1.0 mm).
