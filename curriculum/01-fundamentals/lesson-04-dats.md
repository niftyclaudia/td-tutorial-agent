---
id: "01-04"
title: "DATs — Data and Scripting"
module: "01-fundamentals"
estimated_time: "20 min"
prerequisites: ["01-03"]
tags: ["dats", "python", "scripting", "tables", "text", "callbacks"]
---

# DATs — Data and Scripting

## Objective
Use DATs to store data, write Python scripts, and create event-driven logic. This is where your coding skills come in — DATs are the programmer's playground in TD.

## Concepts
- DATs handle **text and tables** — think strings, CSVs, JSON, and scripts
- Python is TouchDesigner's scripting language (Python 3)
- DATs can **react to events** — a CHOP value changes, a timer fires, a key is pressed
- This is how you add logic and interactivity beyond node connections

## Steps

### Step 1: Text DAT — Store Text
- Create a **Text DAT**
- Click it and you'll see a text editor in the viewer
- Type some text — this DAT stores it
- You can reference this text from Python: `op('text1').text`

### Step 2: Table DAT — Structured Data
- Create a **Table DAT**
- Click it to see a spreadsheet-like editor
- Add some rows and columns — maybe a list of colors:
  - Row 1: `red`, `1`, `0`, `0`
  - Row 2: `green`, `0`, `1`, `0`
  - Row 3: `blue`, `0`, `0`, `1`
- Access cells from Python: `op('table1')[1, 0]` returns the value at row 1, column 0

### Step 3: Evaluate DAT — Run Python Expressions
- Create an **Evaluate DAT**
- In its parameters, type a Python expression: `me.time.seconds`
- The DAT displays the result, updating every frame
- Try: `int(me.time.seconds) % 2` — this alternates between 0 and 1 every second

### Step 4: CHOP Execute DAT — React to Data Changes
- Make sure you have a CHOP in your network (like the LFO from the CHOP lesson)
- Create a **CHOP Execute DAT**
- In Parameters, set the **CHOP** field to your LFO's path (e.g., `../lfo1`)
- Open the DAT's code editor (click the node, look at the text viewer)
- You'll see callback functions like `onValueChange`
- Edit the `onValueChange` function:
  ```python
  def onValueChange(channel, sampleIndex, val, prev):
      print(f"Channel {channel.name} changed to {val:.2f}")
      return
  ```
- Open the **Textport** (Dialogs > Textport) to see the print output
- The function runs every time the CHOP value changes!

### Step 5: Script DAT — Custom Scripts
- Create a **Script DAT** (or use a Text DAT and run it manually)
- Write a simple script:
  ```python
  # Create a circle TOP programmatically
  circle = op('/project1').create(circleTop)
  circle.par.radiusx = 0.3
  circle.par.radiusy = 0.3
  print("Created a circle!")
  ```
- Right-click the DAT and choose **Run Script**
- A Circle TOP appears in your network — you just created it with code!

### Step 6: Python in TouchDesigner — Key Concepts
Essential Python objects in TD:
- `me` — The current operator (the DAT running the script)
- `op('name')` — Reference any operator by name or path
- `op('name').par.paramName` — Access a parameter
- `me.time.seconds` — Current time in seconds
- `absTime.frame` — Current frame number
- `tdu` — TouchDesigner utility module (helpful functions)

### Step 7: Connect Data to Visuals
- Create a Table DAT with color values (like Step 2)
- Create a Circle TOP
- In the Circle TOP's Color parameter, use an expression:
  ```python
  float(op('table1')[0, 1])
  ```
- This reads the red value from your table and applies it to the circle color
- DATs become the bridge between data and visuals

## Challenge
Build a "data-driven" visual:
1. Create a Table DAT with 5 rows of position data (x, y values from 0 to 1)
2. Write a Script DAT that reads the table and creates circles at each position
3. Bonus: Use a CHOP Execute to animate the positions over time

This is where your coding skills give you superpowers in TD.

## Check Understanding
- What's the difference between a Text DAT and a Table DAT?
- How do you reference another operator in Python?
- What does a CHOP Execute DAT do?
