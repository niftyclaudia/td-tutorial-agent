---
id: "03-01"
title: "Capturing and Analyzing Audio"
module: "03-audio-reactive"
estimated_time: "20 min"
prerequisites: ["01-01"]
tags: ["audio", "chops", "audio-device-in", "audio-spectrum", "microphone"]
---

# Capturing and Analyzing Audio

## Objective
Set up audio input from your microphone (or system audio) and extract useful data from it — volume, frequency bands, and beat detection. This is the foundation for all audio-reactive visuals.

## Concepts
- Audio comes in as CHOP channels — left and right audio waveforms
- Raw audio is hard to use directly — you need to **analyze** it
- Common analysis: overall volume (RMS), frequency spectrum, beat detection
- The analyzed values become control signals for your visuals

## Steps

### Step 1: Audio Input
- Create an **Audio Device In CHOP**
- If you have a microphone, you should see the waveform responding to sound
- Play some music on your computer — the waveform should react
- You'll see two channels: `chan1` (left) and `chan2` (right)

### Step 2: Check Your Audio Settings
- If no audio appears, click the CHOP and check Parameters
- **Device**: Select your audio input device (microphone, or system audio loopback)
- On macOS, you might need a tool like BlackHole to capture system audio
- For testing, you can also use an **Audio File In CHOP** and load an MP3

### Step 3: Analyze Volume (RMS)
- Create an **Analyze CHOP** and connect the Audio Device In
- Set **Function** to `RMS Power`
- This gives you a single number representing the current volume level
- Loud sounds = high value, silence = near zero
- This is your most basic audio-reactive control: overall loudness

### Step 4: Smooth the Signal
- The raw RMS jumps around a lot. Create a **Filter CHOP** after the Analyze
- Set **Filter Width** to `0.1` (seconds)
- Now the volume signal is smoother — better for driving visual parameters

### Step 5: Frequency Analysis (Spectrum)
- Create an **Audio Spectrum CHOP** and connect it to the Audio Device In
- This breaks the audio into frequency bands — bass, mids, treble
- You'll see many channels, each representing a frequency range
- Low channels = bass (kick drums), high channels = treble (hi-hats, vocals)

### Step 6: Extract Useful Bands
- Create a **Select CHOP** after the Audio Spectrum
- Pick specific channel ranges that represent:
  - **Bass** (channels 0-5): kick drums, bass guitar
  - **Mids** (channels 10-30): vocals, guitars
  - **Highs** (channels 40+): hi-hats, cymbals
- Create separate **Analyze CHOPs** (RMS) for each band
- Now you have individual volume levels for bass, mids, and highs!

### Step 7: Visualize the Spectrum
- Create a **CHOP to TOP** to see the spectrum as an image
- Connect the Audio Spectrum CHOP
- You'll see a visual representation of the frequency content
- This updates in real-time with the music

## Challenge
Set up a "volume meter" visual:
1. Audio in -> Analyze (RMS) -> Filter (smooth)
2. Use the filtered volume to drive the radius of a Circle TOP
3. Add color: use the bass level for red channel, mids for green, highs for blue
4. Play different types of music and watch how they affect the visual

## Check Understanding
- What does RMS Power measure?
- Why do we filter the audio signal?
- How would you isolate just the bass frequencies?
