# 06 - Surface Operations and Symmetry

## Overview
Once you have created the primary surface patches for the vehicle body or fuselage, you must stitch them together and close the volume before you can split it for 3D printing.

---

## Symmetry and Mirroring

**Never model the entire left and right side of a vehicle simultaneously.** Model the right side perfectly, then use symmetry tools.

### When to Mirror
You can mirror either the Surfaces before thickening, or the Solid Body after thickening. 
- **Mirroring Surfaces:** Recommended for complex aircraft fuselages. It allows you to knit the left and right halves into a single continuous skin, ensuring there is no internal bulkhead or seam down the center unless you specifically want one.
- **Mirroring Bodies:** Use `Insert > Pattern/Mirror > Mirror` and select the entire Solid Body.

---

## Essential Surface Tools

### Trim Surface (Oberfläche trimmen)
When you build overlapping Boundary Surfaces, you must cut away the excess.
- Use `Insert > Surface > Trim Surface`.
- Select the surfaces that intersect.
- Choose whether to "Keep" or "Remove" the selected segments.

### Knit Surface (Oberflächen zusammenfügen)
Individual surface patches are useless for 3D printing. You must sew them into a single watertight quilt. See [SOLIDWORKS Help: Knit Surface](https://help.solidworks.com/2024/English/SolidWorks/Sldworks/HIDD_DVE_KNIT_SURFACE.htm).
- Use `Insert > Surface > Knit Surface`.
- Select all surface patches.
- **Crucial Step:** If the surfaces form a completely enclosed volume (e.g., you've capped the nose and the tail), check the box for **Create Solid** (Volumenkörper erstellen). This instantly converts your surface model into a printable Solid Body.

### Thicken (Verdicken)
If you do not have a fully enclosed volume, you can give your skin a uniform thickness using `Insert > Boss/Base > Thicken`. See [SOLIDWORKS Help: Thicken](https://help.solidworks.com/2023/english/SolidWorks/sldworks/t_thicken_feature.htm).
- As discussed in the Printable Shells chapter, defaulting to a **1.8 mm inward** thicken is highly recommended for FDM printing.

### Dome Feature (Kuppel)
For RC Cars, roofs and hoods are rarely perfectly flat. To quickly add a realistic, organic bubble or crown to a flat surface, use the Dome tool. See [SOLIDWORKS Help: Dome](https://help.solidworks.com/2023/english/SolidWorks/sldworks/t_dome_feature.htm).
- Use `Insert > Features > Dome`.
- Select a flat or slightly curved face (like the roof).
- Set the distance to bubble outward. This provides realistic car styling without complex surface lofts.
