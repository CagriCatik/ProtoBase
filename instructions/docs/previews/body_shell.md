# Interactive 3D Component Previews

This page demonstrates how to embed interactive 3D component previews directly into your project documentation using the included Three.js-based STL viewer.

## How it works

Simply add a `div` element with the class `stl-viewer`, set `data-src` to the path of your STL file, and configure options like grid or background:

```html
<div class="stl-viewer" 
     data-src="../assets/stls/your-component.stl" 
     data-grid="true" 
     data-bg="#1a1a1e" 
     style="height: 500px; border: 1px solid #444; border-radius: 8px;">
</div>
```

---

## Demo Component 1: Left Control Arm

<div class="stl-viewer" data-src="../assets/stls/left-rear-lower-control-arm.stl" data-grid="true" data-bg="#1a1a1e" style="height: 500px; border: 1px solid #444; border-radius: 8px; margin: 20px 0;"></div>

**File:** `left-rear-lower-control-arm.stl`
**Format:** Binary STL (Sample export)

## Demo Component 2: Right Control Arm

<div class="stl-viewer" data-src="../assets/stls/right-rear-lower-control-arm.stl" data-grid="true" data-bg="#1a1a1e" style="height: 500px; border: 1px solid #444; border-radius: 8px; margin: 20px 0;"></div>

**File:** `right-rear-lower-control-arm.stl`
**Format:** Binary STL (Sample export)

---

**Template Version:** 1.0

