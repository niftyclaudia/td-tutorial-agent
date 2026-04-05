---
id: "05-02"
title: "Instancing — Efficient Duplication"
module: "05-advanced"
estimated_time: "30 min"
prerequisites: ["01-03", "01-01"]
tags: ["instancing", "3d", "geometry", "performance", "chops", "advanced"]
---

# Instancing — Efficient Duplication

## Objective
Render thousands of copies of a 3D object efficiently using instancing. This is how you create particle fields, cityscapes, data visualizations, and other "many objects" scenes without killing performance.

## Concepts
- **Instancing** renders many copies of the same geometry in one draw call
- Instead of duplicating SOPs (slow), you tell the GPU "draw this shape 10,000 times at these positions"
- Position, rotation, scale, and color of each instance is driven by CHOP data
- This is GPU-powered — you can render tens of thousands of objects at 60fps

## Steps

### Step 1: Set Up the Base
Create the render pipeline:
1. **Box SOP** — a simple cube (keep it low-poly for thousands of instances)
2. **Geometry COMP** — holds the Box SOP
3. **Camera COMP** — pull back to see the scene (Translate Z = `-20`)
4. **Light COMP** — illuminate the scene
5. **Render TOP** — output (1920x1080)

### Step 2: Create Instance Positions
- Create a **Noise CHOP** with **Number of Channels** set to `3`
- Rename the channels: `tx`, `ty`, `tz` (translate x, y, z)
- Set **Number of Samples** to `1000` — this is 1000 instances!
- Each sample defines the position of one instance

### Step 3: Enable Instancing
- Click the **Geometry COMP**
- In Parameters, find the **Instancing** page
- Turn **Instancing** to `On`
- Set **Instance CHOP** to your Noise CHOP
- Set **Translate X** to `tx`, **Translate Y** to `ty`, **Translate Z** to `tz`

Suddenly, 1000 cubes appear scattered in 3D space!

### Step 4: Add Instance Scale
- Create another **Noise CHOP** with 3 channels: `sx`, `sy`, `sz`
- Use a **Math CHOP** to remap to a reasonable range (0.1 to 0.5)
- On the Geometry COMP instancing page, set Scale channels
- Now each cube has a different size

### Step 5: Add Instance Color
- Create a **Noise CHOP** with 3 channels: `r`, `g`, `b`
- Math CHOP to remap to 0-1
- On the Geometry COMP, set the Color channels
- Each cube is now a different color!

### Step 6: Animate the Instances
- On your position Noise CHOP, set **Speed** to `0.1`
- The cubes now slowly drift around in space
- Add a **Transform SOP** to the Box with rotation: `me.time.seconds * 30`
- Each cube rotates while drifting — looks like floating debris

### Step 7: Audio-Reactive Instances
To make it react to music:
- Take your audio analysis CHOPs (from the audio module)
- Use bass volume to drive the position noise amplitude (cubes spread out on beats)
- Use mids to drive the color hue offset
- Use overall volume to drive the instance scale

### Step 8: Camera Animation
- Animate the Camera COMP position to fly through the field:
  - Translate Z: `me.time.seconds * 2` (moving forward)
  - Translate X: `sin(me.time.seconds * 0.5) * 5` (gentle weave)
  - Rotate Y: `sin(me.time.seconds * 0.3) * 10` (looking around)

## Challenge
Build a "data sculpture":
1. Create a grid of instances (use a Pattern CHOP for regular positions instead of Noise)
2. Drive the Y-height of each instance with audio spectrum data (each column = a frequency)
3. Color by height (low = blue, high = red)
4. You get a 3D audio spectrum visualizer — like a cityscape that dances to music

## Check Understanding
- Why is instancing faster than duplicating SOPs?
- What CHOP data does instancing need?
- How would you create 10,000 instances instead of 1,000?
