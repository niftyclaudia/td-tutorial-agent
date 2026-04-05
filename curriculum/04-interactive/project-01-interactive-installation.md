---
id: "04-03"
title: "Project: Interactive Visual Installation"
module: "04-interactive"
estimated_time: "45 min"
prerequisites: ["04-01", "04-02", "02-01"]
tags: ["project", "interactive", "installation", "mouse", "particles", "responsive"]
---

# Project: Interactive Visual Installation

## Objective
Build an interactive visual piece where the viewer's input shapes the experience. Think museum installation or interactive art piece — the visual world responds to you.

## What You'll Build
A particle-like system where mouse movement creates ripples and trails in a living visual environment. Audio adds another reactive layer.

## Steps

### Step 1: The Living Background
- Noise TOP (animated, resolution 1920x1080)
- HSV Adjust TOP with slowly cycling hue (`me.time.seconds * 0.01`)
- Level TOP — keep it dark (brightness 0.2-0.3). This is the ambient base.

### Step 2: Mouse Interaction Point
- Mouse In CHOP -> Math CHOP (normalize to 0-1)
- Filter CHOP (slight smoothing, 0.03)
- Circle TOP: small bright circle
  - Center X/Y driven by mouse position
  - Radius: `0.02` (small dot)
  - Color: bright white

### Step 3: Ripple Effect
Create expanding rings from the mouse position:
- Circle TOP with a larger radius, thin ring (use **Border Width**)
- Transform TOP with scale driven by a trigger:
  - Mouse click -> Trigger CHOP (attack 0.01, decay 1.0)
  - Map trigger to scale: 0.01 to 0.5 (ring expands)
- Level TOP with opacity driven by inverted trigger (fades as it expands)
- Each click creates an expanding, fading ring

### Step 4: Trail System
- Feedback TOP -> Transform TOP -> Level TOP (opacity 0.97)
- Composite the mouse dot on top each frame
- The mouse leaves glowing trails
- On the Transform in the feedback loop:
  - Scale: `1.002` (trails slowly expand outward)
  - Rotate: driven by mouse X position (trails spiral based on where you are)

### Step 5: Particle-Like Effect
Without actual particles, we can fake it:
- Create a **Noise TOP** at low resolution (256x256)
- **Displace TOP**: Use this noise to displace the trail layer
- Animate the noise: Translate Z = `me.time.seconds * 0.5`
- The trails now flow and distort organically — looks like particles drifting

### Step 6: Audio Layer (Optional)
If audio is available:
- Audio Device In -> Analyze (RMS) -> Filter
- Drive the background Noise TOP's amplitude with volume
- Drive the displacement intensity with bass level
- The environment "breathes" with the music while the mouse adds direct interaction

### Step 7: Composite All Layers
- Background (bottom)
- Trail system with displacement (middle, Add operation)
- Mouse dot + ripples (top, Add operation)
- Bloom TOP for glow
- Level TOP for final contrast
- Null TOP output

### Step 8: Full-Screen Output
- Press **F1** for Perform Mode
- Move your mouse around the screen and watch the visuals respond
- Click to create ripples
- This is your interactive installation!

## Packaging
1. Put everything in a Base COMP
2. Add custom parameters:
   - `trailFade` (0.9 to 0.99)
   - `trailExpansion` (1.0 to 1.01)
   - `rippleSpeed`
   - `colorCycleSpeed`
   - `audioReactivity` (0 to 1)
3. Save as `interactive-installation.toe`

## Challenge
Add multi-touch or multi-input:
1. If you have OSC from a phone, use two fingers as two separate interaction points
2. Each point gets its own trail color
3. When two points are close together, increase the displacement effect (attraction)
4. When far apart, the environment calms down

## Going Further
- Replace mouse with a webcam using **Video Device In TOP** and motion detection
- Use face tracking or hand tracking for touchless interaction
- Output to a projector for a real installation
