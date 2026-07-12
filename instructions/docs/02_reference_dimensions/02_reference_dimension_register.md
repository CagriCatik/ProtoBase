# 02 - Reference Dimension Register Template

## Purpose
Use this register to document all known real-world dimensions, calculate their scaled equivalents, and record manufacturing allowances before creating CAD geometry. This prevents proportional errors later in the design process.

---

## Project Information

- **Project name:** `[Insert Project Name]`
- **Component:** `[Insert Component Name]`
- **Author:** `[Insert Author]`
- **Date:** `[Insert Date]`
- **Target Scale:** `[e.g., 1:10]`
- **Scale Factor Divider:** `[e.g., 10]`

## Global Tolerances
- **Standard 3D Print Clearance:** `[e.g., 0.3mm]`
- **Minimum Wall Thickness:** `[e.g., 2.0mm]`

## Primary Scaling Dimension (The Anchor)
*This is the single most trustworthy dimension you will use to scale the background blueprint images. (e.g., Wheelbase, Wingspan)*

- **Parameter:** `[e.g., Wheelbase]`
- **Original Real-World Dimension:** `[e.g., 2650 mm]`
- **Calculated Target Model Dimension:** `[e.g., 265.0 mm]`
- **Source:** `[e.g., Official Manufacturer Spec Sheet]`

---

## Dimension Register

| Parameter | Original Dimension | Target Scale | Calculated Model Dim | Mfg. Allowance | Final CAD Dim | Source | Confidence | Status |
|---|---:|---:|---:|---:|---:|---|---|---|
| **Overall Length** | `[e.g. 4500 mm]` | `[1:10]` | `[450.0 mm]` | `[0.0 mm]` | **`[450.0 mm]`** | `[Spec Sheet]` | `[High]` | `[Verified]` |
| **Overall Width** | `[e.g. 1800 mm]` | `[1:10]` | `[180.0 mm]` | `[0.0 mm]` | **`[180.0 mm]`** | `[Spec Sheet]` | `[High]` | `[Pending]` |
| **Overall Height** | `[e.g. 1200 mm]` | `[1:10]` | `[120.0 mm]` | `[0.0 mm]` | **`[120.0 mm]`** | `[Blueprint]` | `[Medium]` | `[Pending]` |
| **Internal Cavity Width** | `[N/A]` | `[N/A]` | `[140.0 mm]` | `[+0.5 mm]` | **`[140.5 mm]`** | `[Electronics Box]` | `[High]` | `[Verified]` |
| **Mounting Hole Dia.** | `[N/A]` | `[N/A]` | `[3.0 mm]` | `[+0.2 mm]` | **`[3.2 mm]`** | `[M3 Screw Spec]` | `[High]` | `[Verified]` |

## Notes and Assumptions
*Log any estimated dimensions or conflicting sources here.*

- **Assumption 1:** Overall width in the blueprint includes the side mirrors. Width without mirrors was estimated by measuring pixel ratios.
- **Assumption 2:** ...
