---
id: "01-05"
title: "COMPs — Organization and Components"
module: "01-fundamentals"
estimated_time: "20 min"
prerequisites: ["01-04"]
tags: ["comps", "components", "containers", "base", "organization", "tox"]
---

# COMPs — Organization and Components

## Objective
Learn to organize your network into clean, reusable components. This is like learning to write functions instead of putting everything in main() — essential for any real project.

## Concepts
- COMPs are **containers** that hold sub-networks of other operators
- They're how you organize complex projects into manageable pieces
- Components can be saved as **.tox files** and reused across projects (like libraries)
- Some COMPs have special purposes (Geometry, Camera, Light) but Base COMP is the general-purpose one

## Steps

### Step 1: Create a Base COMP
- Create a **Base COMP** from the COMP tab
- It appears as a grey node — but it's actually a container
- **Double-click** it to "dive inside" — you'll see an empty network
- Press `U` to go back up to the parent level
- This is the fundamental organizational tool in TD

### Step 2: Build Something Inside
- Dive into your Base COMP (double-click)
- Create a small node chain: Noise TOP -> Blur TOP -> Null TOP
- Press `U` to go back up
- The Base COMP now contains a complete sub-network
- Think of it like a function: inputs go in, processing happens inside, output comes out

### Step 3: Create Inputs and Outputs
To pass data in and out of a COMP:
- Dive into your Base COMP
- Create an **In TOP** — this creates an input on the outside of the COMP
- Create an **Out TOP** — this creates an output on the outside of the COMP
- Wire your chain: In TOP -> Noise TOP -> Blur TOP -> Out TOP
- Go back up (`U`) — notice the COMP now has connection nubs on left and right
- You can now wire other nodes into and out of this component!

### Step 4: Custom Parameters
You can add your own parameters to a COMP (like function arguments):
- Right-click the Base COMP and choose **Customize Component**
- In the Component Editor, click **Add Parameter**
- Add a **Float** parameter named `blurAmount`
- Set a default value and range
- Now dive inside the COMP and on the Blur TOP, reference it:
  - Set Blur size to expression: `parent().par.Bluramount`
- `parent()` refers to the COMP that contains the current operator

### Step 5: Organize a Project
A well-organized TD project looks like this:
```
project/
├── base_visuals/        (Base COMP — all visual generation)
│   ├── noise_gen        (creates the noise patterns)
│   ├── shape_gen        (creates shapes)
│   └── compositor       (layers everything)
├── base_audio/          (Base COMP — audio processing)
│   ├── audio_in         (captures microphone)
│   └── analyzer         (frequency analysis)
├── base_controls/       (Base COMP — parameter controls)
│   └── control panel    (sliders, buttons)
└── output/              (final render output)
```

### Step 6: Save as TOX
- Right-click your Base COMP
- Choose **Save Component .tox**
- Save it to your `projects/` folder
- This .tox file can be imported into any TD project
- It's like publishing a package — self-contained and reusable

### Step 7: The Palette
- Go to **Dialogs > Palette** (or the Palette browser)
- This is TouchDesigner's built-in library of pre-made components
- Browse through categories: Tools, Rendering, UI, etc.
- Drag any palette component into your network to use it
- These are all just .tox files made by the community and Derivative

## Challenge
Organize something you've already built:
1. Take your feedback loop from the TOPs lesson
2. Package it into a Base COMP with:
   - An In TOP for the input image
   - Custom parameters for: fade amount, rotation speed, scale
   - An Out TOP for the result
3. Save it as a .tox file
4. Create a new project and import it — does it still work?

This is how professionals work in TD — reusable, parameterized components.

## Check Understanding
- How do you dive into and out of a COMP?
- What are In/Out TOPs used for?
- How do you reference a COMP's custom parameter from inside it?
- What is a .tox file?
