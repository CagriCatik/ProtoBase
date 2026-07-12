# 02 - Material Properties

## 1. Purpose
Selecting the correct material before you begin CAD modeling dictates your minimum wall thicknesses, internal bracing requirements, and clearance tolerances.

## 2. Common Engineering Materials

### PLA (Polylactic Acid)
- **Primary Use:** Visual prototypes, master patterns, large non-load-bearing shells.
- **Properties:** Extremely stiff, brittle, low shrinkage. Outstanding dimensional accuracy and ease of printing.
- **Weakness:** Low glass transition temperature (~60°C). Will warp in a hot car. Creeps under continuous load.

### PETG (Polyethylene Terephthalate Glycol)
- **Primary Use:** Mechanical prototypes, moderate temperature environments, living hinges, snap fits.
- **Properties:** High impact resistance, excellent layer adhesion, more ductile than PLA.
- **Weakness:** Prone to stringing, bridging is inferior to PLA, can stick permanently to glass beds if no release agent is used.

### ABS / ASA
- **Primary Use:** Final automotive components, drone frames, high-temp applications.
- **Properties:** High heat deflection (~95°C), excellent impact resistance, sands and finishes beautifully, can be vapor smoothed. ASA adds UV resistance for outdoor use.
- **Weakness:** High shrinkage. Requires an enclosed printer. Releases VOCs during printing (ventilation required).

### TPU (Thermoplastic Polyurethane)
- **Primary Use:** Tires, gaskets, bumpers, flexible joints.
- **Properties:** Extreme impact absorption, wear resistance. Flexibility depends on Shore Hardness (e.g., 95A is stiff like a skateboard wheel, 85A is soft like a rubber band) and wall thickness.
- **Weakness:** Very slow print speeds. Severe stringing if retraction is not perfectly tuned.

## 3. Shrinkage and Tolerance Planning
When designing for ABS/ASA, holes will shrink more than they do in PLA. 
- If an M3 screw hole in PLA requires a 3.1mm CAD diameter for a tight fit, it may require 3.3mm in ABS. 
- Always print a Tolerance Coupon in the intended final material before committing to a 40-hour print.
