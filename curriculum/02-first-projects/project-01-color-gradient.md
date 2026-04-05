---
id: "02-01"
title: "Project: Dynamic Color Gradient"
module: "02-first-projects"
estimated_time: "30 min"
prerequisites: ["01-02"]
tags: ["project", "ramp", "lfo", "color", "hsv", "animation"]
---

# Project: Dynamic Color Gradient

## Objective
Build an animated color gradient that smoothly shifts through the spectrum. Your first complete visual piece — something you could actually use as a live wallpaper or VJ background.

## What You'll Build
A full-screen gradient that continuously morphs colors, with controls for speed and color range.

## Steps

### Step 1: Create the Base Gradient
- Create a **Ramp TOP**
- Set **Type** to `Radial` for a circular gradient (or `Linear` for a classic horizontal one)
- Set resolution to **1920x1080** in the Common tab

### Step 2: Animate the Color with HSV
- Create an **HSV Adjust TOP** and connect the Ramp to it
- In Parameters, set **Hue Offset** to an expression: `me.time.seconds * 0.05`
- The gradient now slowly shifts through all colors!
- Adjust the multiplier to change speed (smaller = slower)

### Step 3: Add a Second Layer
- Create another **Ramp TOP** with **Type** set to `Linear` and a different direction
- Create another **HSV Adjust TOP** on this one with a different speed: `me.time.seconds * 0.08`
- Create a **Composite TOP** and connect both adjusted ramps
- Set Operation to `Multiply` — the two gradients interact and create more complex color patterns

### Step 4: Add Organic Movement
- Create a **Noise TOP** (set resolution to match)
- Create a **Displace TOP**
- Connect your Composite output to Displace input 1
- Connect the Noise TOP to Displace input 2
- Set **Displace Weight** to `0.03`
- The gradient now has subtle organic movement

### Step 5: Animate the Noise
- On the Noise TOP, set **Translate Z** to `me.time.seconds * 0.2`
- The displacement pattern now continuously evolves
- This creates a lava-lamp-like flowing effect

### Step 6: Polish and Output
- Add a **Level TOP** to fine-tune brightness and contrast
- Add a soft **Blur TOP** (size 2-3) to smooth everything
- End with a **Null TOP** as your output
- Middle-click the Null to see it full-size

### Step 7: Package It
- Select all nodes, right-click, and choose **Collapse Selected** to put them in a Base COMP
- Or manually create a Base COMP and move everything inside
- Add custom parameters for: color speed, displacement amount, blur intensity

## Challenge
Make it reactive:
1. Add an **LFO CHOP** that controls the displacement weight
2. The gradient "breathes" — pulsing between smooth and distorted
3. Try adding a **Feedback TOP** with subtle scale for a dreamy infinite feel

## Final Result
You should have a mesmerizing, ever-changing color field that runs in real-time. Save the project as a .toe file in your `projects/` folder.
