---
id: "04-02"
title: "MIDI and OSC Control"
module: "04-interactive"
estimated_time: "25 min"
prerequisites: ["04-01"]
tags: ["midi", "osc", "controllers", "external-input", "mapping"]
---

# MIDI and OSC Control

## Objective
Connect external controllers (MIDI devices, phones, other software) to control your TouchDesigner visuals. This is how live performers control their visuals.

## Concepts
- **MIDI**: A protocol for musical devices. Knobs, faders, pads on controllers send MIDI messages
- **OSC**: Open Sound Control — a newer, more flexible protocol. Apps on phones/tablets can send OSC
- Both come into TD as CHOP channels — same workflow as mouse/keyboard input

## Steps

### Step 1: MIDI Input (If You Have a Controller)
- Create a **MIDI In CHOP**
- In Parameters, select your MIDI device from the **Device** dropdown
- Turn knobs or press buttons on your controller — channels appear!
- Each control is a channel with values typically 0-127 (or 0-1 normalized)
- If you don't have a MIDI controller, skip to Step 3 for OSC (you can use your phone)

### Step 2: Map MIDI to Parameters
- Create a **Math CHOP** to remap MIDI values:
  - From Range: `0` to `127`
  - To Range: whatever your parameter needs (e.g., `0` to `1`)
- Use Select CHOP to pick specific channels (specific knobs/faders)
- Wire them to visual parameters just like you did with mouse input
- Example: MIDI fader -> blur amount, MIDI knob -> color hue

### Step 3: OSC Input (Works with Phone Apps)
OSC is great because you can use free apps on your phone as controllers:
- **iOS**: TouchOSC, hexler.net/touchosc
- **Android**: TouchOSC or Open Stage Control

Setup:
- Create an **OSC In CHOP**
- Set the **Port** (default 9000)
- In your phone app, set the target IP to your computer's IP address and the same port
- When you move controls in the app, channels appear in the OSC In CHOP!

### Step 4: OSC from Other Software
OSC also works between programs on the same computer:
- Other creative tools (Ableton, Max/MSP, Processing) can send OSC
- Set the IP to `127.0.0.1` (localhost) and choose a port
- This lets you build multi-software performance setups

### Step 5: Build a Control Panel
For a professional setup:
- Create a **Base COMP** called `controls`
- Inside, set up all your input sources (MIDI In, OSC In, Mouse In)
- Use **Select CHOPs** and **Math CHOPs** to normalize everything to 0-1
- Use **Merge CHOP** to combine all controls into one output
- Name your channels descriptively: `blur`, `hueSpeed`, `brightness`, `beatSensitivity`

### Step 6: MIDI Map (The Easy Way)
TouchDesigner has a built-in MIDI mapping system:
- Right-click any parameter in the Parameter panel
- Choose **MIDI Map...**
- Move the knob/fader on your controller you want to assign
- Done! The parameter is now MIDI-controlled
- This is the fastest way to map controls without any node wiring

### Step 7: Sending OSC Out
You can also send data OUT from TouchDesigner:
- Create an **OSC Out CHOP**
- Set the target IP and port
- Connect any CHOP data to it
- This lets TD control other software, lighting systems, or other TD instances

## Challenge
Build a "VJ controller" setup:
1. Use your phone as an OSC controller (or MIDI if you have a controller)
2. Map at least 4 controls to parameters in one of your earlier projects:
   - Speed/tempo of animations
   - Color palette selection
   - Effect intensity (blur, feedback, displacement)
   - Overall brightness
3. Practice "performing" — adjust parameters in real-time while music plays

## Check Understanding
- What's the difference between MIDI and OSC?
- How do you normalize MIDI values (0-127) to a 0-1 range?
- What's the fastest way to MIDI-map a parameter without building nodes?
