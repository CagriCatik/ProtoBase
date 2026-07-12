# 07 - Planforms and Profiles

## Overview
When designing external aerodynamic shapes or chassis outlines, you often need to trace precise 2D footprints (Planforms) and import true engineering profiles (like aircraft airfoils).

---

## 1. Sketching the Planform (Grundriss)
Before modeling 3D surfaces, establish the 2D footprint of the appendage or body from a top-down view (Top Plane).

**Aircraft Wing Example:**
1. Draw the centerline (fuselage axis).
2. Draw the half-wingspan (e.g., 652.5 mm).
3. Draw the Root Chord (240 mm) and Tip Chord (160 mm).
4. Connect the leading and trailing edges.

**RC Car Chassis/Underbody Example:**
1. Draw the centerline.
2. Outline the maximum width at the front and rear axles.
3. Draw the wheel well cutouts from the top-down view.
4. Establish the front splitter and rear diffuser boundaries.

This 2D sketch serves as your master reference for placing 3D profiles.

---

## 2. Importing Coordinate Profiles

To get an accurate aerodynamic profile (like the Eppler E205 airfoil) into SOLIDWORKS, use the **Curve Through XYZ Points** feature. See [SOLIDWORKS Help: Curve Through XYZ Points](https://help.solidworks.com/2023/english/SolidWorks/sldworks/t_Curve_Through_XYZ_Points.htm).

### Preparing the Data
1. Download the coordinate `.dat` or `.txt` file (e.g., from Airfoil Tools).
2. Open it in Excel or a text editor.
3. SOLIDWORKS requires exactly three columns (X, Y, Z) delimited by tabs or spaces.
4. **Important:** Remove all text headers, titles, or blank lines. The file must contain *only* numbers.
5. Save as a `.txt` file.

### Inserting the Curve
1. Go to `Insert > Curve > Curve Through XYZ Points`.
2. Click **Browse** and select your `.txt` file.
3. The points will populate the table, and a yellow preview curve will appear.
4. Click OK.

### Scaling the Profile
The imported curve will likely have a length of 1.0 mm. It must be scaled to match your planform.
1. Create a new sketch on the appropriate reference plane (e.g., the Root plane).
2. Select the imported Curve in the feature tree and click **Convert Entities** (Elemente konvertieren).
3. Hide the original Curve.
4. Group the converted spline into a **Block** (`Tools > Blocks > Make`).
5. Select the block and change its scale factor to match your desired length (e.g., scale factor of 240 for a 240mm Root Chord).
6. Position the block so it aligns with your Planform sketch.
