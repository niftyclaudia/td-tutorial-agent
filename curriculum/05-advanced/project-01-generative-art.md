---
id: "05-03"
title: "Project: Generative Art Piece"
module: "05-advanced"
estimated_time: "60 min"
prerequisites: ["05-01", "05-02"]
tags: ["project", "generative", "art", "shaders", "instancing", "composition", "advanced"]
---

# Project: Generative Art Piece

## Objective
Create a polished generative art piece that combines everything you've learned — shaders, instancing, audio reactivity, and compositing. This is your capstone project — something portfolio-worthy.

## What You'll Build
A multi-layered generative artwork with:
- A custom GLSL shader background
- Instanced 3D geometry
- Audio reactivity
- Post-processing
- The whole thing evolving endlessly — no two moments are the same

## Steps

### Step 1: Concept
Before building, decide on a theme. Some ideas:
- **Cosmic**: Stars, nebulae, galaxies — dark background, bright particles
- **Organic**: Flowing, biological, underwater — soft colors, slow movement
- **Geometric**: Clean shapes, hard edges, symmetry — bold colors, rhythmic
- **Glitch**: Digital artifacts, distortion, error aesthetics — bright, chaotic

Pick one and let it guide your choices.

### Step 2: Shader Background
Create a GLSL TOP for the base layer. Here's a starting point for a "cosmic" theme:
```glsl
uniform float uTime;
uniform float uBass;
out vec4 fragColor;

void main()
{
    vec2 uv = vUV.st - 0.5;
    float d = length(uv);

    // Swirling nebula
    float angle = atan(uv.y, uv.x);
    float spiral = sin(angle * 3.0 + d * 10.0 - uTime * 0.5) * 0.5 + 0.5;

    // Pulsing with bass
    float pulse = 1.0 + uBass * 0.3;

    vec3 color = vec3(
        spiral * 0.3 * pulse,
        spiral * 0.1,
        spiral * 0.5 + d * 0.3
    );

    // Vignette (dark edges)
    color *= 1.0 - d * 1.5;

    fragColor = vec4(color, 1.0);
}
```
Wire `uTime` to `me.time.seconds` and `uBass` to your bass analysis CHOP.

### Step 3: Instanced Particle Field
1. **Sphere SOP** with very low rows/columns (4x4 — small, faceted gem shapes)
2. **Geometry COMP** with instancing enabled
3. **Noise CHOPs** for position (3 channels, 2000 samples)
   - Amplitude: `8` (spread wide)
   - Speed: `0.05` (slow drift)
4. **Noise CHOPs** for scale (remap to 0.02-0.1 — small particles)
5. **Noise CHOPs** for color — remap to your theme's palette
6. **Camera COMP** with slow animated orbit
7. **Render TOP** with transparency enabled

### Step 4: Audio-Reactive Instancing
Connect your audio analysis:
- Bass trigger -> position noise amplitude (particles scatter on beat)
- Mids -> color hue cycling speed
- Overall volume -> camera zoom (subtle, 0.95-1.05 range)
- High frequencies -> particle scale variation

### Step 5: Geometric Layer
Add a structured geometric element for contrast:
- **Circle TOP** or custom GLSL shape
- Transform with rotation driven by time
- Scale pulsing with audio
- This gives visual anchor against the organic particle field

### Step 6: Composite the Layers
Layer order (bottom to top):
1. GLSL shader background
2. Instanced particle render (Composite operation: Add)
3. Geometric overlay (Composite operation: Screen)
4. Optional: Feedback loop on the composite for trails

### Step 7: Post-Processing Chain
1. **Bloom TOP** — make bright areas glow (critical for the "polished" look)
2. **HSV Adjust TOP** — fine-tune overall saturation and hue
3. **Level TOP** — final contrast and brightness
4. **Blur TOP** — very subtle (size 1-2) for anti-aliasing
5. **Null TOP** — final output

### Step 8: The Feedback Layer
Add a subtle feedback loop on the final composite:
- Feedback -> Transform (scale 1.003, rotate 0.5) -> Level (opacity 0.85)
- Composite back with the main output
- This creates persistent, evolving trails
- Adjust opacity carefully — too high and it becomes muddy

### Step 9: Perform Mode
- Press **F1** for full-screen output
- Let it run for a while — generative art reveals itself over time
- Record a video: use **Movie File Out TOP** to save frames
- Set resolution and codec for quality output

### Step 10: Save and Document
- Save as `generative-art.toe` in your projects folder
- Take screenshots of your favorite moments
- Consider recording a 30-60 second loop for your portfolio

## Variations
After completing the base piece, try these variations:
1. **Dark mode**: Invert the palette. Black particles on white background.
2. **Data-driven**: Replace audio with data from a CSV or API
3. **Interactive**: Add mouse interaction — particles avoid or attract to the cursor
4. **Multi-screen**: Duplicate the output with different camera angles for a triptych

## Reflection
You've now used:
- GLSL shaders (custom GPU code)
- Instancing (thousands of 3D objects)
- Audio analysis and beat detection
- Compositing and feedback loops
- Post-processing
- Components and organization

This is a real creative coding toolkit. Every professional TD artist uses these same techniques — you just built your first portfolio piece with them.

## What's Next
- Share your work! The TouchDesigner community is incredibly supportive
- Explore the TD Palette for inspiration
- Try replicating effects you see in music videos or live shows
- Check your `saved-tutorials/` folder for techniques to explore next
- Come back to `/td-tutor` anytime to review concepts or get new challenges
