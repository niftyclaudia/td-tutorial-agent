---
id: "02-02"
title: "Project: Hypnotic Shape Animation"
module: "02-first-projects"
estimated_time: "30 min"
prerequisites: ["01-01", "01-02"]
tags: ["project", "animation", "transform", "feedback", "shapes", "patterns"]
---

# Project: Hypnotic Shape Animation

## Objective
Create a mesmerizing geometric animation using shapes, transforms, and feedback. Think kaleidoscope meets screen saver — endlessly evolving patterns.

## What You'll Build
A shape that duplicates, rotates, and trails into a hypnotic spiral pattern.

## Steps

### Step 1: Create a Shape
- Create a **Rectangle TOP** (or Circle TOP — your choice)
- Set resolution to **1920x1080**
- Make it small: set **Width** and **Height** to `0.1`
- Set the **Color** to something bright

### Step 2: Offset the Shape
- Create a **Transform TOP** and connect the shape
- Set **Translate X** to `0.2` — move it off-center
- This offset is important — it creates the spiral effect when we rotate

### Step 3: The Feedback Loop
Build the magic loop:
1. Create a **Feedback TOP**
2. Create a **Transform TOP** (name it `transform_feedback`)
3. Create a **Level TOP**
4. Create a **Composite TOP**

Wire it:
- Feedback -> transform_feedback -> Level -> Composite
- Your original shape (from Step 2) -> Composite (second input)
- Composite -> back to Feedback

### Step 4: Configure the Loop
- On **transform_feedback**: Set **Rotate** to `3` (degrees per frame)
- On **transform_feedback**: Set **Scale** to `0.99` (slight shrink each frame)
- On **Level TOP**: Set **Opacity** to `0.97` (slight fade each frame)
- On **Composite TOP**: Set **Operation** to `Add`

You should see the shape trailing into a spiral!

### Step 5: Add Color Variation
- Insert an **HSV Adjust TOP** in the feedback loop (after transform_feedback)
- Set **Hue Offset** to `0.005` — each copy shifts color slightly
- Now the spiral cycles through the rainbow

### Step 6: Animate Parameters
- On the main Transform (Step 2), set Translate X to: `sin(me.time.seconds) * 0.3`
- Set Translate Y to: `cos(me.time.seconds * 0.7) * 0.2`
- The shape now orbits around, leaving spiral trails

### Step 7: Experiment
Try different combinations:
- Change the rotation speed (more dramatic spirals)
- Change the scale value (zoom in or out)
- Try negative rotation
- Use a different shape (star, line, text)
- Add a **Blur TOP** in the loop for smoky trails

## Challenge
Create a dual-spiral:
1. Make two shapes on opposite sides of center
2. Rotate them in opposite directions
3. Use different colors for each
4. The two spirals interweave — very hypnotic

Save this as `hypnotic-spiral.toe` in your projects folder.
