---
id: "04-01"
title: "Mouse and Keyboard Input"
module: "04-interactive"
estimated_time: "20 min"
prerequisites: ["01-01", "01-02"]
tags: ["input", "mouse", "keyboard", "interactivity", "chops"]
---

# Mouse and Keyboard Input

## Objective
Make your visuals respond to mouse position, clicks, and keyboard input. This is the first step toward interactive installations.

## Concepts
- TouchDesigner can capture input from mice, keyboards, MIDI controllers, and more
- Input data comes in as CHOPs — channels of numbers you can wire to visual parameters
- Mouse position gives you X/Y coordinates, clicks give you triggers

## Steps

### Step 1: Mouse Position
- Create a **Mouse In CHOP**
- You'll see channels for `tx` (x position), `ty` (y position), and button states
- Move your mouse — the values update in real-time
- The values are in pixel coordinates by default

### Step 2: Normalize the Values
- Create a **Math CHOP** and connect the Mouse In
- In the **Range** tab:
  - From Range: `0` to `1920` (your screen width) for tx
  - To Range: `0` to `1`
- Now mouse X maps to 0-1 — much easier to use as a parameter
- Do the same for ty with your screen height

### Step 3: Drive a Visual
- Create a **Circle TOP** (1920x1080)
- Set **Center X** to expression: `op('math1')['tx']`
- Set **Center Y** to expression: `op('math1')['ty']`
- The circle follows your mouse!

### Step 4: Smooth Mouse Movement
- Insert a **Filter CHOP** between Mouse In and Math
- Set **Filter Width** to `0.05`
- Now the circle follows with a smooth, laggy motion — feels more organic
- Increase the filter for more delay, decrease for snappier response

### Step 5: Mouse Clicks
- The Mouse In CHOP has channels like `left`, `middle`, `right`
- These are 1 when pressed, 0 when released
- Create a **Trigger CHOP** connected to the `left` button channel
- Use this to flash a visual on click, change colors, or spawn effects

### Step 6: Keyboard Input
- Create a **Keyboard In CHOP**
- Press keys and watch channels appear for each key
- Each key is a channel that's 1 when held, 0 when released
- Use specific keys to toggle effects on/off or switch between visual modes

### Step 7: Build a Simple Interactive Piece
Combine what you have:
1. Mouse position drives a glowing circle (Circle TOP + Blur TOP)
2. Mouse click triggers a color flash (Trigger CHOP -> Level TOP brightness)
3. Feedback loop creates mouse trails (Feedback + Level with 0.95 opacity)
4. Keyboard number keys switch the circle's color

## Challenge
Create a "drawing tool":
1. Mouse position drives a small bright dot
2. Feedback loop with very slow fade (0.99 opacity) creates persistent trails
3. Left click changes the color
4. Right click clears the canvas (set Feedback to bypass momentarily)
5. Keyboard keys change the brush size

## Check Understanding
- What CHOP captures mouse position?
- Why normalize mouse coordinates to 0-1?
- How would you detect a mouse click as a one-time event (not held)?
