---
id: "02-03"
title: "Project: Noise Landscape"
module: "02-first-projects"
estimated_time: "40 min"
prerequisites: ["01-02", "01-03"]
tags: ["project", "noise", "3d", "terrain", "rendering", "landscape"]
---

# Project: Noise Landscape

## Objective
Build a 3D terrain that morphs in real-time using noise displacement. This project combines SOPs and TOPs — you'll create a living landscape.

## What You'll Build
An animated 3D terrain with lighting, color mapping, and camera movement. Like flying over an alien planet.

## Steps

### Step 1: Create the Terrain Base
- Create a **Grid SOP**
- Set **Rows** to `100` and **Columns** to `100` (dense mesh for smooth terrain)
- Set **Size X** and **Size Y** to `10` (make it large)

### Step 2: Displace with Noise
- Create a **Noise SOP** and connect the Grid
- Set **Amplitude** to `1.5` (height of the mountains)
- Set **Period** to `3` (scale of the features)
- Animate it: Set **Offset Z** to `me.time.seconds * 0.3`
- You now have a flowing, morphing terrain!

### Step 3: Set Up the Render
1. Create a **Geometry COMP** — set its SOP path to your Noise SOP
2. Create a **Camera COMP**:
   - **Translate Y**: `3` (above the terrain)
   - **Translate Z**: `-5` (pulled back)
   - **Rotate X**: `30` (looking down at an angle)
3. Create a **Light COMP**:
   - **Translate Y**: `5`
   - **Light Type**: `Directional`
4. Create a **Render TOP** (1920x1080 resolution)

### Step 4: Add a Material
- Create a **Phong MAT** (from the MAT tab)
- Set **Diffuse Color** to a terrain color (earthy brown or sci-fi blue)
- Enable **Specular** with a subtle highlight
- Assign it to the Geometry COMP's Material parameter

### Step 5: Color by Height
For more interesting coloring:
- Create a **Ramp TOP** — this will be our color map
- Set up colors: blue at bottom, green in middle, white at top
- On the Phong MAT, use this ramp as the **Color Map**
- Now the terrain has altitude-based coloring!

### Step 6: Camera Movement
Make it feel like flying:
- On the Camera COMP, animate the position:
  - **Translate Z**: `me.time.seconds * 0.5` (slowly moving forward)
  - **Translate X**: `sin(me.time.seconds * 0.3) * 2` (gentle swaying)
- The camera now drifts over the landscape

### Step 7: Post-Processing
After the Render TOP:
- Add a **Bloom TOP** for atmospheric glow on the highlights
- Add a **Level TOP** — boost contrast slightly
- Add a **Noise TOP** composited at very low opacity for film grain
- End with **Null TOP** as output

### Step 8: Add Fog (Optional)
- On the Render TOP, enable **Fog** in the parameters
- Set fog color to match your scene's atmosphere
- Adjust density so distant terrain fades — creates depth

## Challenge
Create a "neon wireframe" version:
1. On the Phong MAT, set **Wire Frame** rendering
2. Use a dark background with bright wireframe color
3. Add a **Bloom TOP** for neon glow
4. Animate the noise faster for an 80s retro feel
5. Add a **Feedback TOP** with slight fade for motion trails

Save as `noise-landscape.toe` in your projects folder.
