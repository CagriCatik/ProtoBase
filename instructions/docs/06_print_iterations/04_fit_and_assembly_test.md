# 04 - Fit and Assembly Test

## Project Information
- **Project name:** `[Insert Project Name]`
- **Assembly/Sub-Assembly:** `[Insert Assembly Name]`
- **Iteration ID:** `[e.g., ITR-01]`
- **Date:** `[YYYY-MM-DD]`

## Component Interfaces

| Component A | Component B | Interface Type | Tested Result | Required Action |
|---|---|---|---|---|
| `[Front_Shell_R02]` | `[Main_Chassis_R01]` | `[Alignment Pins]` | `[Too tight. Pins sheared upon insertion.]` | `[Increase hole clearance in Front_Shell to 0.3mm.]` |
| `[Front_Shell_R02]` | `[Main_Chassis_R01]` | `[M3 Heat-Set Insert Boss]` | `[Boss split when inserting brass thread.]` | `[Increase boss outer diameter by 1.0mm in CAD.]` |
| `[Left_Wing_R01]` | `[Fuselage_R03]` | `[Carbon Tube Spar (8mm)]` | `[Loose fit, tube rattles.]` | `[Decrease spar hole diameter from 8.2mm to 8.1mm.]` |
| `[Battery_Door_R01]` | `[Main_Chassis_R01]` | `[Snap Fit Joint]` | `[Perfect fit, audible click.]` | `[None, Approved.]` |

## Interference / Clearance Checks
- Are there any visible gaps in the assembled shell? `[e.g., Yes, 0.5mm gap visible between roof and door panel.]`
- Do moving parts rub? `[e.g., No, suspension arms cycle smoothly.]`

## Fastener Log
- **M3x8mm SHCS:** `[Qty 4] - [Threaded into heat-set inserts on chassis.]`
- **M4x12mm Countersunk:** `[Qty 2] - [Used for main motor mount.]`
- **CA Glue / Cyanoacrylate:** `[Used to bond rear wing splits. Cured instantly, no fogging on PLA.]`
