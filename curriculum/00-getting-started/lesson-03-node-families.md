---
id: "00-03"
title: "The Five Operator Families"
module: "00-getting-started"
estimated_time: "15 min"
prerequisites: ["00-02"]
tags: ["operators", "chops", "tops", "sops", "dats", "comps", "families", "data-types"]
---

# The Five Operator Families

## Objective
Understand the five operator families in TouchDesigner and what kind of data each one works with. This is like learning the data types of a programming language — once you know these, everything else makes sense.

## Concepts
- TouchDesigner has **five families** of operators, each handling a different type of data
- Operators can only connect to other operators of the **same family** (with some exceptions)
- Converting between families is a key skill (like type casting in code)

## Steps

### Step 1: Meet the Families

Open the OP Create Dialog (double-click background or `Tab`). Notice the tabs at the top — these are the five families:

| Family | Color | What It Does | Analogy |
|--------|-------|-------------|---------|
| **CHOP** | Green | Channels of numbers (audio, motion, control data) | Data streams / signals |
| **TOP** | Purple | 2D textures and images (GPU-processed) | Image buffers |
| **SOP** | Blue | 3D geometry (points, polygons, meshes) | 3D mesh objects |
| **DAT** | Teal | Text and tables (strings, scripts, data) | Strings / spreadsheets |
| **COMP** | Grey | Components (containers, UI, 3D scenes) | Classes / containers |

### Step 2: Create One of Each
Let's place one operator from each family to see how they look:

1. **CHOP**: Create a **Noise CHOP** (green node) — generates random number channels
2. **TOP**: Create a **Noise TOP** (purple node) — generates a random texture pattern
3. **SOP**: Create a **Sphere SOP** (blue node) — creates a 3D sphere
4. **DAT**: Create a **Text DAT** (teal node) — holds text content
5. **COMP**: Create a **Container COMP** (grey node) — a container for other nodes

Notice the color coding — you can always tell what family a node belongs to by its color.

### Step 3: Try Connecting Across Families
- Try to wire the Noise CHOP (green) to the Noise TOP (purple)
- It won't let you! Operators can only connect within their own family
- This is by design — it keeps your data flow clean and predictable

### Step 4: Understand the Data
Click each node and observe its output:

- **Noise CHOP**: Look at the viewer — you see wavy lines. These are **channels** of numbers changing over time. Like an audio signal or animation curve.
- **Noise TOP**: You see a colorful static pattern. This is a **2D image** — pixels with color values. Everything runs on the GPU.
- **Sphere SOP**: You see a 3D wireframe sphere. This is **geometry** — points and polygons in 3D space.
- **Text DAT**: You see text content. This is **data** — strings, tables, scripts.
- **Container COMP**: This opens up a sub-network when you dive into it (double-click). It's a **container** for organizing complex projects.

### Step 5: The Conversion Pattern
To pass data between families, you use special converter nodes:
- **CHOP to TOP**: Use a **CHOP to TOP** node
- **TOP to CHOP**: Use a **TOP to CHOP** node
- **SOP to DAT**: Use a **SOP to DAT** node
- And so on...

We'll practice these conversions in the Fundamentals module. For now, just know they exist.

### Step 6: The Mental Model
Think of it this way:
- **CHOPs** are your data/signal layer (like backend processing)
- **TOPs** are your visual layer (like the frontend render)
- **SOPs** are your 3D geometry layer
- **DATs** are your text/config layer
- **COMPs** are your organizational layer (like modules/packages)

Most projects involve CHOPs controlling TOPs, with SOPs for 3D elements, DATs for scripting, and COMPs to keep things organized.

## Challenge
Create a simple two-node chain in each family:
1. Noise CHOP -> Math CHOP (try multiplying the signal)
2. Circle TOP -> Blur TOP (blur the circle)
3. Sphere SOP -> Transform SOP (move the sphere)
4. Text DAT -> Null DAT (pass text through)

Get a feel for how each family's nodes connect and what their outputs look like.

## Check Understanding
- Can you name the five operator families and their colors?
- Why can't you connect a CHOP to a TOP directly?
- Which family would you use for processing audio? For generating images? For 3D objects?
