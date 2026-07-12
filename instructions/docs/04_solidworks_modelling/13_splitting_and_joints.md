# 09 - Splitting and Joints

## Overview

Most 1:10 scale RC car bodies or large display models exceed the build volume of a standard desktop 3D printer. You must split the model into printable segments and design robust joints to reassemble them.

---

## Printer Build Volumes and Margins

Bambu Lab lists approximately:
- **P1S:** 256 × 256 × 256 mm
- **A1 mini:** 180 × 180 × 180 mm

> [!WARNING]
> Usable space is always reduced by skirt/brim requirements, exclusion zones, and toolhead clearance. **Do not design a part exactly equal to the nominal envelope.**

**Practical Target Envelopes (Recommended Margins):**
- P1S planning target: ~245 × 245 × 245 mm
- A1 mini planning target: ~170 × 170 × 170 mm

---

## Choose Split Lines Deliberately

A split line is a permanent scar on your model unless you intend to spend hours filling and sanding.

**Good Split Locations (Automotive Examples):**
- Real-world panel lines (door gaps, hood cutlines, trunk edges).
- Transitions between body panels and plastic bumpers.
- Hidden undersides (e.g., lower side skirts).
- Roof-to-rear transitions.
- The symmetry plane (straight down the middle) if necessary.

**Avoid Placing Seams:**
- Across broad, high-gloss highlight surfaces (like the middle of the roof).
- Through tight compound-curvature corners.
- Through thin trailing edges (e.g., wing tips).
- Directly through a highly loaded boss or structural mount.

### Printer-Specific Splitting Strategies

**Bambu Lab P1S (Fewer Splits):**
The P1S volume allows you to keep large structural sections intact, minimizing weak glue joints. A typical 1:10 scale breakdown:
1. `01_Front_Bumper`
2. `02_Front_Body` (Hood and front fenders)
3. `03_Cabin_Roof`
4. `04_Rear_Body` (Quarter panels and trunk)
5. `05_Rear_Bumper`
6. `06_Left_Side_Skirt`
7. `07_Right_Side_Skirt`
8. `08_Rear_Wing`

**Bambu Lab A1 mini (High-Fragmentation):**
The A1 mini requires a highly fragmented approach for a 1:10 body. Use the A1 mini primarily for details (headlights, mirrors, grilles, wheels, dashboard) or split the body heavily:
- Left/Right halves for bumpers and fenders.
- Separate doors and roof panels.
- Separate wing blades from wing mounts.

---

## SOLIDWORKS Split Workflow

There are several ways to split a model in SOLIDWORKS. The **Multibody Master** approach is generally the safest for 3D printing.

### Method A: The Split Feature
1. Create a plane or surface at the intended split location.
2. Go to **Insert > Features > Split**.
3. Select your plane/surface as the trim tool.
4. Choose the resulting bodies to retain and name them.

### Method B: Cut with Surface
Create an oversized cutting surface, use **Insert > Cut > With Surface**, and choose the side to remove. You must manage configurations to keep both halves.

### Method C: Multibody Master (Recommended)
Keep all print segments as separate solid bodies within one single master `.SLDPRT` file. This preserves global alignment, allows you to model joints across the gap easily, and lets you perform interference checks without managing a complex assembly. You can right-click any body and select "Save to New File" or just hide the other bodies when exporting the STL/3MF.

---

## Joint Types

When joining split bodies, a simple flat butt-joint glued together is weak and difficult to align. Use engineered joints.

### Tongue-and-Groove (Lap Joint)
**Advantages:** Controls lateral alignment, increases surface area for glue, hides light leakage through the seam.
**Considerations:** Add clearance based on your test coupons. Taper or chamfer the entry so it slides in easily.

### Connection Tabs (Verbindungslaschen)
For thin outer body shells, an internal bridging tab provides excellent gluing surface without complicating the outer split line.
- **Width:** 10–15 mm
- **Thickness:** 2.0–2.5 mm
- **Overlap per part:** 8–12 mm
- **Clearance to outer skin:** Minimum 1.0 mm to prevent sink marks.
*Tip: Integrate the tab permanently on one half of the shell during CAD, and leave a sliding pocket on the other half.*

### Pins and Sockets (Passstifte)
**Advantages:** Simple, easy to print (print pins horizontally for strength), useful for dry fitting.
**Considerations:** Use several non-collinear pins to prevent rotation. Avoid very long, tight pins that jam if there is a tiny angular error.
- **For PLA Prints:** A 3.0 mm pin requires a 3.3–3.4 mm hole.
- **For ABS Prints:** A 3.0 mm pin requires a 3.4–3.5 mm hole due to shrinkage.

### Flange and Screws
**Advantages:** Allows for serviceable panels and internal modules.
**Considerations:** Add heat-set inserts or captive nuts where repeated removal is expected.

### Alignment Strategy
A joint should constrain all required degrees of freedom without becoming over-constrained.
- Use one primary datum face.
- Use one secondary lateral locator.
- Provide clearance on all non-locating features.
- Always include lead-in chamfers on pegs and slots!
