---
id: "01-02"
title: "TOPs — The Visual Engine"
module: "01-fundamentals"
estimated_time: "25 min"
prerequisites: ["01-01"]
tags: ["tops", "textures", "compositing", "feedback", "gpu", "visuals"]
---

# TOPs — The Visual Engine

## Objective
Build a layered visual composition using multiple TOPs. You'll learn compositing, feedback loops, and how to create visuals that look legitimately cool.

## Concepts
- TOPs process 2D textures (images) entirely on the **GPU** — they're fast
- Every TOP has a resolution (width x height) and outputs RGBA pixels
- You can layer, blend, distort, and transform images by chaining TOPs together
- Feedback loops (feeding output back to input) create trails and echoes

## Steps

### Step 1: Build a Base Layer
- Create a **Ramp TOP** — this generates a gradient
- In Parameters, set **Type** to `Radial` for a circular gradient
- Set the resolution to 1280x720 in the **Common** tab

### Step 2: Add a Shape Layer
- Create a **Circle TOP**
- Set its resolution to match (1280x720)
- Change the **Color** to something bright — maybe a hot pink or electric blue

### Step 3: Composite — Layer Images Together
- Create a **Composite TOP**
- Connect both the Ramp and Circle to it (the Composite accepts multiple inputs)
- In Parameters, set **Operation** to `Add`
- The circle now glows on top of the gradient!
- Try other operations: `Multiply`, `Screen`, `Over` — each blends differently

### Step 4: Add Motion with Displace
- Create a **Noise TOP** (this generates a random texture)
- Create a **Displace TOP**
- Connect your Composite output to the first input of Displace
- Connect the Noise TOP to the second input (this is the displacement map)
- In Displace parameters, set **Displace Weight** to `0.02` to start
- Your image is now warping and flowing! The noise texture pushes pixels around

### Step 5: Feedback Loop — Create Trails
This is where it gets magical:
- Create a **Feedback TOP**
- Create a **Level TOP**
- Wire it as a loop:
  - Feedback TOP output -> Level TOP -> Composite TOP (add as another input)
  - Composite TOP output -> Feedback TOP input
- On the Level TOP, set **Opacity** to `0.95`
- You should see trails forming — each frame slightly fades the previous one

The feedback loop is one of TouchDesigner's most powerful techniques. Old frames persist and blend with new ones.

### Step 6: Add a Transform for Movement
- Insert a **Transform TOP** into the feedback loop (between Feedback and Level)
- Set **Rotate** to `0.5` — now the trails spin!
- Set **Scale** to `1.01` — the trails zoom outward
- Experiment with these values. Small numbers create subtle effects.

### Step 7: Final Output
- Add a **Null TOP** at the end of your chain
- This is your output node — always end with a Null for clean organization
- Middle-click it to see the full-size result

## Challenge
Create an "infinite tunnel" effect:
1. Start with a shape (circle or rectangle)
2. Use Feedback + Transform with slight scale-down and rotation
3. Use Level to fade each frame
4. Add color shifting with an **HSV Adjust TOP** in the loop
5. Try adding Displace with animated Noise for organic warping

Post your result or screenshot — this one tends to look amazing with minimal effort.

## Check Understanding
- What does the Composite TOP do?
- How does a Feedback loop work?
- Why do we set Level opacity to less than 1 in a feedback loop?
