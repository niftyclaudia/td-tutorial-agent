---
id: "00-02"
title: "Your First Node"
module: "00-getting-started"
estimated_time: "15 min"
prerequisites: ["00-01"]
tags: ["nodes", "operators", "circle-top", "creating-nodes", "connections"]
---

# Your First Node

## Objective
Create your first operator (node), connect it to another, and see visual output. This is the core workflow of TouchDesigner — everything you build follows this pattern.

## Concepts
- **Operators** (OPs) are the building blocks. Each one does one thing: generate an image, process audio, transform 3D geometry, etc.
- You create operators and **wire them together** to build complex visuals
- Think of it like a Unix pipeline: each node transforms data and passes it downstream

## Steps

### Step 1: Open the OP Create Dialog
- **Double-click** on the empty network background (or press `Tab`)
- A dialog appears with all available operators, organized by family
- This is like your toolbox — every node you'll ever use is in here

### Step 2: Create a Circle TOP
- In the OP Create Dialog, click the **TOP** tab (these are 2D texture operators)
- Find and click **Circle**
- A purple node appears in your network — that's a Circle TOP!
- You should see a white circle on a black background in the node's preview

### Step 3: Inspect the Circle
- Click the Circle node to select it
- Look at the Parameters panel:
  - **Radius**: Controls how big the circle is
  - **Center**: Where the circle is positioned
  - **Color**: What color it is (try clicking the color swatch!)
- Change the **Radius X** and **Radius Y** values. Watch the circle change in real time.

### Step 4: Create a Null TOP
- Double-click the background again (or press `Tab`)
- Go to **TOP** tab and find **Null**
- Place it to the right of your Circle
- A Null is like a "passthrough" — it doesn't change the image, but it's useful as an output point

### Step 5: Connect Them
- Hover over the **right edge** of the Circle node — you'll see a small connection nub appear
- Click and drag from that nub to the **left edge** of the Null node
- A wire connects them! The Null now shows the same circle image
- This is the fundamental pattern: data flows left to right through connected operators

### Step 6: Add an Effect
- Double-click the background, go to **TOP** tab
- Find **Blur** and place it between the Circle and Null
- Delete the old wire (click the wire, press `Delete`)
- Connect: Circle -> Blur -> Null
- In the Blur's parameters, increase the **Size** value
- Watch your sharp circle become a soft glow!

## Challenge
Try adding more effects in the chain. Can you make the circle look like a neon light? Experiment with:
- **Level TOP**: Adjust brightness and contrast
- **HSV Adjust TOP**: Change the color
- **Composite TOP**: Layer multiple images

The goal isn't to make something perfect — it's to get comfortable creating nodes and connecting them.

## Check Understanding
- Can you create a new operator using the OP Create Dialog?
- Can you connect two nodes with a wire?
- Do you understand that data flows left to right?
