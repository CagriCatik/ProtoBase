# 06 - Design Change Request Template

## Overview
A Design Change Request (DCR) is required when an inspected part fails to meet functional, dimensional, or aesthetic criteria, and a modification to the source CAD model or slicing profile is necessary.

---

## Change Request Form

### 1. Request Details
| Field | Data |
|-------|------|
| **Date:** | YYYY-MM-DD |
| **Component Name:** | [e.g., Left Rear Lower Control Arm] |
| **Current CAD Revision:** | R03 |
| **Failed Test / Report Ref:** | [Link to Dimensional Inspection or Fit Test] |

### 2. Problem Description
Provide a clear, objective statement of the failure. Do not propose the solution here.
- *Example: The 5mm pivot pin hole printed at 4.75mm, causing an interference fit that prevents the suspension arm from swinging freely.*

### 3. Root Cause Analysis
Identify whether this is a design flaw, a slicing error, or a material constraint.
- [ ] CAD dimension is incorrect.
- [ ] Printer/Material shrinkage was greater than expected.
- [ ] Overhang sag caused dimensional inaccuracy.
- [ ] Other: 

### 4. Proposed Solution
Detail the exact change requested in the CAD model or slicer.
- *Example: Increase the diameter of the pivot pin hole in `Master_Skeleton.SLDPRT` from 5.10mm to 5.35mm to compensate for ABS shrinkage.*

### 5. Implementation & Verification
| Action | Responsible | Status |
|--------|-------------|--------|
| Modify CAD Model | | [ ] Pending |
| Export New STL (R04) | | [ ] Pending |
| Slice & Print | | [ ] Pending |
| Verify Dimension | | [ ] Pending |

---

**Approval:** 
*(Sign-off when the new revision passes inspection)*
