---
id: "01-01"
title: "CHOPs — Working with Signals"
module: "01-fundamentals"
estimated_time: "25 min"
prerequisites: ["00-03"]
tags: ["chops", "channels", "noise", "lfo", "math", "signals"]
---

# CHOPs — Working with Signals

## Objective
Build a signal chain that generates motion data and transforms it. By the end, you'll have a smooth oscillating value you can use to drive any visual parameter.

## Concepts
- CHOPs process **channels** — named streams of numbers that change over time
- Think of them as data pipelines: each CHOP transforms the signal passing through
- CHOPs run on the CPU and are great for control signals, audio, and animation data

## Steps

### Step 1: Create a Noise CHOP
- Open OP Create Dialog (`Tab`), go to **CHOP** tab
- Create a **Noise CHOP**
- Click it and look at the viewer — you see a squiggly line. That's a channel of random values changing over time
- In Parameters, notice **Period** (how fast it changes) and **Amplitude** (how big the values are)

### Step 2: Understand the Viewer
- The X-axis is time (samples), the Y-axis is the value
- The channel name is shown (default: `chan1`)
- Try changing **Period** to `2` — the noise gets slower and smoother
- Try changing **Amplitude** to `0.5` — the values stay between -0.5 and 0.5

### Step 3: Add an LFO CHOP
- Create an **LFO CHOP** (Low Frequency Oscillator)
- This generates a repeating wave — sine, triangle, square, etc.
- In Parameters, set **Type** to `Sine` and **Frequency** to `0.5`
- You'll see a smooth sine wave — this is the bread and butter of animation in TD

### Step 4: Math CHOP — Transform the Signal
- Create a **Math CHOP** and connect the LFO to it
- The Math CHOP lets you do arithmetic on channels
- In the **Range** tab of Parameters:
  - Set **From Range**: `-1` to `1` (the LFO's output range)
  - Set **To Range**: `0` to `1` (remap to 0-1 range)
- Now your sine wave oscillates between 0 and 1 instead of -1 and 1
- This is incredibly useful — many parameters expect 0-1 values

### Step 5: Merge Multiple Channels
- Create a **Merge CHOP**
- Connect both the Noise CHOP and the remapped LFO (Math CHOP output) to it
- The Merge combines channels from multiple sources into one output
- You should see two lines in the viewer — both channels in one node

### Step 6: Use a CHOP Value in a TOP Parameter
- Create a **Circle TOP** (from the TOP tab)
- Click the Circle TOP, find the **Radius** parameter
- Right-click on the Radius X parameter and choose **Expression**
- Type: `op('lfo1')['chan1']`
- The circle's radius now pulses with the LFO! You just connected a CHOP to a visual parameter

### Step 7: Export Method (Alternative)
- There's an even easier way: **CHOP Export**
- On the Math CHOP, click the small **export flag** (the arrow icon at the bottom)
- Then drag the channel name onto the parameter you want to drive
- This creates a persistent connection without typing expressions

## Challenge
Create a "breathing" animation:
1. LFO CHOP (sine wave, frequency ~0.3) for smooth breathing rhythm
2. Math CHOP to remap from 0.3 to 0.7 range
3. Use this to drive the radius of a Circle TOP
4. Add a second LFO at a different frequency to drive the circle's color

Make it look like a pulsing orb. Bonus: add a Blur TOP after the Circle to give it a glow.

## Check Understanding
- What is a "channel" in CHOP terms?
- How do you remap a signal from one range to another?
- Can you name two ways to connect a CHOP value to a TOP parameter?
