# 08 - Angles, Dihedral, and Fenders

## Overview
Appendages like wings and wheel arches are rarely perfectly flat or perpendicular to the body. To ensure aerodynamic stability or correct wheel clearance, you must use angled reference planes and twisted profiles.

---

## 1. Aircraft Wing Dihedral (V-Form)

Dihedral is the upward angle of the wings from the root to the tip. For example, a +6° dihedral means the wingtip is significantly higher than the root.

### Implementation in SOLIDWORKS
Do not try to angle the loft arbitrarily. Set up your reference planes correctly first:
1. Create your **Root Plane** (usually the Right Plane or offset parallel to it).
2. Create an axis or a sketch line along the Root Chord.
3. Create the **Tip Plane** at the half-wingspan distance.
4. Instead of leaving the Tip Plane parallel to the Root Plane, create an angled plane. Use a top-down reference line and an intersecting point, and specify a `6°` angle relative to the horizontal standard plane (Top Plane).

When you place your Tip Airfoil sketch on this angled plane, the airfoil will automatically sit higher, generating the dihedral.

---

## 2. Aircraft Wing Twist (Schränkung / Washout)

Aerodynamic twist (washout) helps prevent tip stalls. It means the trailing edge of the tip profile is raised relative to the leading edge, giving it a negative angle of attack compared to the root (e.g., -1° to -3°).

### Implementation in SOLIDWORKS
Because you converted your imported XYZ airfoil into a **Block** (as covered in Chapter 07), adding twist is incredibly simple:
1. Edit the Tip Airfoil sketch.
2. Select the Airfoil Block.
3. In the Block PropertyManager, find the **Angle** parameter.
4. Enter the twist angle (e.g., `-2°`).
5. Ensure the center of rotation is correct (usually the quarter-chord point or the leading edge).

By angling the block within the sketch, the subsequent Boundary Surface will naturally interpolate the twist along the entire span of the wing.

---

## 3. RC Car Fender Flares (Radläufe)

Just like a wing, a car's wheel arches (fender flares) must extend outward and curve downward over the wheels. 

1. Create a reference plane offset from the car's centerline to represent the outermost edge of the fender.
2. If the car has an aggressive stance (wider at the bottom), tilt this plane at an angle (e.g., 5° inward toward the roof).
3. Sketch the outermost wheel arch profile on this plane.
4. Draw 3D guide curves connecting the main body of the car to this outer arch. Use Pierce relations to ensure they lock.
5. Loft or Boundary Surface between the car body and the fender profile.
