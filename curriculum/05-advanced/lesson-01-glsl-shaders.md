---
id: "05-01"
title: "Introduction to GLSL Shaders"
module: "05-advanced"
estimated_time: "30 min"
prerequisites: ["01-02"]
tags: ["glsl", "shaders", "gpu", "fragment-shader", "advanced", "code"]
---

# Introduction to GLSL Shaders

## Objective
Write your first custom GLSL shader in TouchDesigner. Shaders run on the GPU and give you pixel-level control over your visuals — they're the secret weapon for unique, high-performance effects.

## Concepts
- **GLSL** (OpenGL Shading Language) is code that runs on your graphics card
- A **fragment shader** runs for every pixel, every frame — massively parallel
- In TD, you write shaders using the **GLSL TOP**
- You control the output color of each pixel based on position, time, textures, and CHOP values
- Even simple shaders create mesmerizing visuals because they run at GPU speed

## Steps

### Step 1: Create a GLSL TOP
- Create a **GLSL TOP** from the TOP tab
- Click it — you'll see a default colored output
- Look at the Parameters: there's a **Pixel** tab where the shader code lives
- Click the arrow to edit in a Text DAT (easier for longer code)

### Step 2: Your First Shader — Color Gradient
Replace the pixel shader code with:
```glsl
out vec4 fragColor;

void main()
{
    vec2 uv = vUV.st;
    fragColor = vec4(uv.x, uv.y, 0.5, 1.0);
}
```
- `vUV.st` gives the current pixel's position (0-1 range, x and y)
- `fragColor` is the output color (red, green, blue, alpha)
- This creates a gradient: red increases left-to-right, green increases bottom-to-top

### Step 3: Add Time Animation
```glsl
uniform float uTime;
out vec4 fragColor;

void main()
{
    vec2 uv = vUV.st;
    float r = sin(uv.x * 10.0 + uTime) * 0.5 + 0.5;
    float g = sin(uv.y * 10.0 + uTime * 1.3) * 0.5 + 0.5;
    float b = sin((uv.x + uv.y) * 5.0 + uTime * 0.7) * 0.5 + 0.5;
    fragColor = vec4(r, g, b, 1.0);
}
```
- In the GLSL TOP parameters, add a **Uniform** named `uTime`
- Set its value to expression: `me.time.seconds`
- Now the shader animates! Waves of color flow across the screen.

### Step 4: Classic Shader Pattern — Circles
```glsl
uniform float uTime;
out vec4 fragColor;

void main()
{
    vec2 uv = vUV.st - 0.5;  // center the coordinates
    float d = length(uv);     // distance from center
    float ring = sin(d * 30.0 - uTime * 3.0) * 0.5 + 0.5;
    fragColor = vec4(ring, ring * 0.5, ring * 0.8, 1.0);
}
```
This creates expanding concentric rings — a classic shader effect.

### Step 5: Use an Input Texture
- Connect another TOP (like a Noise TOP or movie) to the GLSL TOP's first input
- Access it in the shader:
```glsl
uniform float uTime;
out vec4 fragColor;

void main()
{
    vec2 uv = vUV.st;
    // Distort the UV coordinates
    uv.x += sin(uv.y * 10.0 + uTime) * 0.05;
    uv.y += cos(uv.x * 10.0 + uTime) * 0.05;
    // Sample the input texture with distorted UVs
    vec4 color = texture(sTD2DInputs[0], uv);
    fragColor = color;
}
```
This creates a wavy distortion effect on any input image.

### Step 6: Drive Shader Parameters with CHOPs
- Add more uniforms to your GLSL TOP (like `uBass`, `uMouse`)
- Wire CHOP values to them using expressions
- Now your shader reacts to audio, mouse, or any other data
- This is incredibly powerful: GPU-speed visuals driven by real-time data

### Step 7: Shader Resources
For inspiration and learning:
- Shadertoy.com — thousands of GLSL shaders (most can be adapted to TD)
- The Book of Shaders (thebookofshaders.com) — excellent GLSL tutorial
- TD's GLSL documentation covers TD-specific uniforms and inputs

## Challenge
Write a shader that creates a "plasma" effect:
1. Use multiple overlapping sine waves with different frequencies
2. Animate with time
3. Add a CHOP uniform for speed control
4. Try adding the mouse position as a uniform to warp the plasma around the cursor

## Check Understanding
- What does a fragment shader do?
- How do you pass time into a shader?
- How do you sample an input texture in a GLSL TOP?
