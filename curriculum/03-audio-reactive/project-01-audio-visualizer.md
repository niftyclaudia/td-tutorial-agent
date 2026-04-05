---
id: "03-03"
title: "Project: Audio Visualizer"
module: "03-audio-reactive"
estimated_time: "45 min"
prerequisites: ["03-01", "03-02"]
tags: ["project", "audio-reactive", "visualizer", "feedback", "compositing", "performance"]
---

# Project: Audio Visualizer

## Objective
Build a complete audio-reactive visualizer — the kind you'd see projected at a concert or running behind a DJ set. Combines everything from the audio lessons into one polished piece.

## What You'll Build
A multi-layered visualizer with beat-reactive shapes, flowing backgrounds, and a spectrum display. Runs in real-time with any music source.

## Steps

### Step 1: Audio Analysis Setup
Build your analysis chain (reuse from previous lessons):
- Audio Device In CHOP (or Audio File In for testing)
- Three analysis branches:
  1. Bass: Audio Spectrum -> Select (low bands) -> Analyze (RMS) -> Trigger (punchy)
  2. Mids: Audio Spectrum -> Select (mid bands) -> Analyze (RMS) -> Filter (smooth)
  3. Overall volume: Analyze (RMS) -> Filter (medium smooth)

### Step 2: Background Layer
- Noise TOP (animated: Translate Z = `me.time.seconds * 0.1`)
- HSV Adjust TOP with hue driven by the mids signal
- Level TOP with brightness driven by overall volume (subtle, 0.3-0.6 range)
- This gives you a flowing, color-shifting background

### Step 3: Beat Shape Layer
- Circle TOP (or any shape you like)
- Transform TOP with scale driven by the bass trigger (remap 0-1 to 0.3-0.8)
- Blur TOP with size driven by bass trigger decay (creates a "punch then glow" effect)
- HSV Adjust with hue offset slowly cycling: `me.time.seconds * 0.02`

### Step 4: Spectrum Bar Layer
- CHOP to TOP from the Audio Spectrum (creates a spectrum image)
- Transform TOP: scale it and position it (maybe at the bottom of the screen)
- Level TOP: boost the brightness
- This gives you a classic frequency bar visualization

### Step 5: Composite Everything
- Create a **Composite TOP** with all three layers:
  1. Background (bottom layer)
  2. Beat shape (middle layer, operation: Add)
  3. Spectrum bars (top layer, operation: Add)
- Adjust opacity of each layer until the balance looks good

### Step 6: Add a Feedback Loop
For the magic touch:
- Feedback TOP -> Transform TOP (rotate `1`, scale `0.995`) -> Level TOP (opacity `0.9`)
- Composite this with your main output using Add
- Beat shapes now leave spiraling trails

### Step 7: Final Polish
- Add a **Bloom TOP** for that glow-y look
- Add a **Level TOP** for final contrast/brightness
- Add a **Crop TOP** or adjust resolution to 1920x1080
- End with **Null TOP**

### Step 8: Package as a Component
- Select all nodes and organize into a **Base COMP**
- Add custom parameters:
  - `sensitivity` (how reactive to audio)
  - `colorSpeed` (how fast colors cycle)
  - `feedbackAmount` (trail intensity)
  - `trailRotation` (spiral speed)
- This becomes your reusable visualizer component

## Tips for Live Use
- Press **F1** for Perform Mode (full-screen output)
- Use an **Audio File In CHOP** for testing, switch to **Audio Device In** for live
- If performance is slow, reduce the resolution or Noise TOP complexity
- Save as `audio-visualizer.toe` and keep it ready for music sessions

## Challenge
Personalize it — make this YOUR visualizer:
1. Swap the circle for a custom shape or text (your name, a logo)
2. Add a 3D element: Render a beat-reactive sphere and composite it in
3. Try different feedback transforms: zoom instead of rotate, or both
4. Add a second audio source (microphone for voice-reactive overlay)

This project is meant to grow with you. Come back and enhance it as you learn more.
