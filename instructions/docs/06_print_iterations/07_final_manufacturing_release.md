# 07 - Final Manufacturing Release

## Overview
The Final Manufacturing Release (FMR) document serves as the absolute baseline for producing the final, usable components. Once a component reaches this stage, its CAD, STL, and slicing profiles are locked. Any future changes require a formal Design Change Request and a bump in the major revision number.

---

## Release Certificate

### 1. Component Identification
| Field | Data |
|-------|------|
| **Component Name:** | [e.g., Front Bumper Assembly] |
| **Final CAD Revision:** | R05 |
| **Release Date:** | YYYY-MM-DD |

### 2. Validated Manufacturing Parameters
These exact parameters produced the accepted physical prototype and must not be altered for production runs without re-validation.

| Parameter | Validated Value |
|-----------|-----------------|
| **Printer:** | Bambu Lab P1S |
| **Nozzle Size:** | 0.4 mm Hardened Steel |
| **Material / Brand:** | ABS (Polymaker) |
| **Layer Height:** | 0.20 mm |
| **Wall Loops:** | 4 |
| **Infill:** | 15% Gyroid |
| **Cooling Override:** | Max 30% fan to prevent layer delamination |
| **Shrinkage Scaling:** | 100.4% (X/Y) applied in slicer |

### 3. File Archive
Ensure the following files are frozen in the repository:
- [ ] `[Component_Name]_R05.SLDPRT`
- [ ] `[Component_Name]_R05.STEP`
- [ ] `[Component_Name]_R05.3MF` (Contains exact slicer settings and orientation)

### 4. Sign-Off
This component has passed all dimensional, fit, and functional testing and is cleared for final manufacture.

**Approved By:** ___________________________
