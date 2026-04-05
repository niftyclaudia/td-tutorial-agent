---
id: "01-03"
title: "SOPs — 3D Geometry"
module: "01-fundamentals"
estimated_time: "25 min"
prerequisites: ["01-02"]
tags: ["sops", "geometry", "3d", "sphere", "transform", "noise-deform", "rendering"]
---

# SOPs — 3D Geometry

## Objective
Create 3D geometry, deform it with noise, and render it to a 2D image. This bridges the 3D and 2D worlds in TouchDesigner.

## Concepts
- SOPs work with **3D geometry** — points, polygons, and meshes
- They run on the CPU (unlike TOPs which run on the GPU)
- To see 3D geometry as a visual, you need to **render** it — this converts SOPs to TOPs
- The render pipeline needs three things: geometry, a camera, and a light

## Steps

### Step 1: Create a Sphere
- Create a **Sphere SOP** from the SOP tab
- You'll see a wireframe sphere in the node's viewer
- In Parameters, notice **Rows** and **Columns** — these control the mesh density
- Set both to `30` for a smooth sphere

### Step 2: Transform It
- Create a **Transform SOP** and connect the Sphere to it
- In Parameters:
  - Set **Rotate Y** to an expression: `me.time.seconds * 30`
  - This rotates the sphere 30 degrees per second
- The sphere is now spinning! Expressions in SOP parameters work the same as in TOPs

### Step 3: Deform with Noise
- Create a **Noise SOP** and connect the Transform output to it
- The sphere's surface is now displaced by noise — it looks like an alien blob!
- In Parameters:
  - **Amplitude**: Controls how extreme the deformation is (try `0.2`)
  - **Period**: Controls the scale of the noise bumps
  - **Offset**: Animate this to make the noise move. Set Z offset to `me.time.seconds`
- Now you have a continuously morphing organic shape

### Step 4: Set Up the Render Pipeline
To see this as an actual image, you need a render setup:

1. Create a **Geometry COMP** — drag your SOP chain's final node (Noise SOP) into it, or set its SOP parameter to reference your Noise SOP
2. Create a **Camera COMP** — this is the viewpoint
3. Create a **Light COMP** — this illuminates the scene
4. Create a **Render TOP** — this captures the 3D scene as a 2D image

### Step 5: Configure the Render
- Click the **Render TOP**
- In Parameters, you should see references to your Camera and Light
- If the geometry isn't visible, make sure the Geometry COMP's **Render** flag is on
- You should now see your morphing blob rendered as a proper 3D image with lighting!

### Step 6: Enhance the Look
- On the Light COMP, try changing the **Light Type** to `Point` and moving its position
- On the Camera COMP, adjust the **Translate Z** to zoom in/out
- Add a **Phong MAT** (Material) for better surface shading:
  - Create a Phong MAT
  - Assign it to the Geometry COMP's Material parameter
  - Change the **Diffuse Color** to a color you like
  - Enable **Specular** for shiny highlights

### Step 7: Post-Process
- After the Render TOP, add a **Bloom TOP** or **Blur TOP** for a soft glow
- Add a **Level TOP** to adjust brightness and contrast
- End with a **Null TOP** as your output

## Challenge
Create a "living planet":
1. Sphere SOP with high polygon count
2. Noise SOP with animated offset (slowly morphing surface)
3. Render with dramatic lighting (try colored lights)
4. Post-process with a subtle glow
5. Bonus: Use a second Noise SOP with different settings for continents vs oceans look

## Check Understanding
- What three components do you need to render 3D geometry?
- What does a Noise SOP do to geometry?
- How do you make a SOP parameter animate over time?
