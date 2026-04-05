---
id: "03-02"
title: "Beat Detection and Mapping"
module: "03-audio-reactive"
estimated_time: "25 min"
prerequisites: ["03-01"]
tags: ["audio", "beat-detection", "mapping", "trigger", "envelope", "chops"]
---

# Beat Detection and Mapping

## Objective
Detect beats in music and create punchy, responsive triggers that drive visuals. Go from smooth volume levels to sharp, rhythmic reactions.

## Concepts
- Beat detection finds sudden spikes in audio energy (usually bass)
- A **trigger** converts a continuous signal into on/off events
- An **envelope** shapes the trigger into a smooth attack-decay curve
- Mapping these to visual parameters creates that "music video" feel

## Steps

### Step 1: Isolate the Bass
Start from your audio setup (lesson 03-01):
- Audio Device In -> Audio Spectrum -> Select CHOP (bass channels only)
- Add Analyze CHOP (RMS) to get the bass volume level
- Add Filter CHOP (very short filter, 0.02s) to keep it punchy

### Step 2: Create a Beat Trigger
- Create a **Trigger CHOP** and connect the filtered bass signal
- In Parameters:
  - **Trigger Threshold**: Set to `0.3` (adjust based on your audio — this is the level that counts as a "beat")
  - **Attack Length**: `0.01` (seconds — fast snap to 1)
  - **Decay Length**: `0.15` (seconds — smooth fade back to 0)
- When a beat hits, the Trigger outputs a sharp pulse that rises to 1 and decays back to 0

### Step 3: Test with Music
- Play music with a clear beat (electronic music works great)
- Watch the Trigger CHOP viewer — you should see pulses on each kick drum
- Adjust the threshold until it catches beats reliably without false triggers
- If it triggers too often, raise the threshold. If it misses beats, lower it.

### Step 4: Shape the Response
Different visuals need different envelope shapes:
- **Punchy flash**: Short attack (0.01), short decay (0.1)
- **Smooth pulse**: Short attack (0.01), longer decay (0.3)
- **Sustained swell**: Longer attack (0.1), long decay (0.5)

Create multiple Trigger CHOPs with different shapes for different visual elements.

### Step 5: Map to Visual Parameters
Now connect your beat triggers to TOPs:
- **Size pulse**: Beat trigger -> Circle TOP radius (circle grows on each beat)
- **Brightness flash**: Beat trigger -> Level TOP brightness (screen flashes)
- **Color shift**: Beat trigger -> HSV Adjust hue offset (color changes on beat)
- **Zoom punch**: Beat trigger -> Transform TOP scale (zoom in on beat)

For each mapping, use a Math CHOP to remap the 0-1 trigger range to the parameter range you need.

### Step 6: Multi-Band Reactions
Create separate triggers for different frequency bands:
- **Bass trigger** -> Controls scale/size (big, physical movements)
- **Mid trigger** -> Controls color/hue (melodic changes)
- **High trigger** -> Controls detail/particles (crispy textures)

This makes the visual react to different parts of the music independently.

### Step 7: The Speed CHOP (Alternative)
For more musical analysis:
- Create a **Speed CHOP** connected to your bass signal
- This measures the rate of change (first derivative)
- High speed values = sudden changes = beats
- Sometimes more reliable than threshold-based detection

## Challenge
Build a "beat reactor" base:
1. Three separate frequency bands (bass, mids, highs) each with their own Trigger
2. Bass drives a pulsing shape (scale)
3. Mids drive color cycling (hue)
4. Highs drive a particle-like noise effect (displacement amount)
5. Package it all in a Base COMP with an audio input and visual output

This becomes your reusable beat-reactive building block for the visualizer project.

## Check Understanding
- What does the Trigger CHOP threshold control?
- Why use different decay lengths for different visual elements?
- How would you make a visual react only to hi-hats and not kick drums?
