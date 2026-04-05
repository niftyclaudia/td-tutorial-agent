# Operator Families Deep Reference

## CHOP — Channel Operators (Green)

**What they do**: Process streams of numbers. Think of CHOPs as your signal processing layer.

**Data type**: Named channels, each containing a series of samples (numbers).

**Common uses**:
- Audio input and processing
- Animation curves and motion
- LFOs (oscillators) for driving parameters
- Math operations on signals
- MIDI and OSC input
- Timing and triggers

**Key operators**:
- **Noise**: Generates smooth random values — great for organic motion
- **LFO**: Low-frequency oscillator — sine, square, triangle waves
- **Audio Device In**: Captures microphone/line-in audio
- **Math**: Add, multiply, range, and remap values
- **Filter**: Smooth out noisy data
- **Constant**: A fixed value (like a variable)
- **Timer**: Countdown and elapsed time
- **Select**: Pick specific channels from a multi-channel CHOP

---

## TOP — Texture Operators (Purple)

**What they do**: Generate and process 2D images on the GPU. Anything visual and 2D.

**Data type**: 2D textures (grids of pixels with RGBA values).

**Common uses**:
- Generating shapes, patterns, gradients
- Video playback and processing
- Compositing (layering images)
- GPU-accelerated effects (blur, glow, distortion)
- Rendering 3D scenes to 2D
- Display output

**Key operators**:
- **Circle**: Generates a circle shape
- **Noise**: Generates random texture patterns
- **Ramp**: Creates gradient fills
- **Blur**: Gaussian blur effect
- **Level**: Brightness, contrast, gamma adjustment
- **Composite**: Layers multiple images (add, multiply, over)
- **Render**: Renders a 3D scene (from SOPs) to a 2D image
- **Movie File In**: Loads video or image files
- **Feedback**: Feeds output back into input (creates trails, echoes)

---

## SOP — Surface Operators (Blue)

**What they do**: Create and modify 3D geometry — points, polygons, and meshes.

**Data type**: 3D geometry (points with positions, normals, colors, UVs).

**Common uses**:
- Creating 3D shapes (sphere, box, grid, custom geometry)
- Transforming geometry (move, rotate, scale)
- Deforming surfaces with noise
- Particle systems
- Instancing (duplicating geometry efficiently)

**Key operators**:
- **Sphere**: Creates a sphere mesh
- **Box**: Creates a box mesh
- **Grid**: Creates a flat grid (useful as a deformable surface)
- **Noise**: Deforms geometry with noise displacement
- **Transform**: Move, rotate, scale geometry
- **Merge**: Combine multiple geometries into one
- **Line**: Creates a line or curve

---

## DAT — Data Operators (Teal)

**What they do**: Handle text, tables, and scripts. The "data and logic" layer.

**Data type**: Text strings or tables (rows and columns).

**Common uses**:
- Python scripting and callbacks
- Storing configuration data
- Processing text and CSV files
- Web communication (WebSocket, HTTP)
- OSC message handling

**Key operators**:
- **Text**: Holds multi-line text content
- **Table**: Holds tabular data (like a spreadsheet)
- **CHOP Execute**: Runs Python when CHOP values change
- **Script**: General-purpose Python scripting
- **Web Client**: Makes HTTP requests
- **WebSocket**: Real-time web communication
- **Evaluate**: Evaluates Python expressions

---

## COMP — Component Operators (Grey)

**What they do**: Organize and contain networks. Components are containers that hold sub-networks of operators.

**Data type**: Sub-networks (they contain other operators inside them).

**Common uses**:
- Organizing complex projects into modules
- Creating reusable components (saved as .tox files)
- Building UI panels
- Setting up 3D scenes (with Camera and Light COMPs)
- Output display management

**Key operators**:
- **Base**: Generic container — use for organizing networks
- **Container**: UI container — for building control panels
- **Geometry**: Holds SOP geometry for 3D rendering
- **Camera**: Defines the viewpoint for 3D rendering
- **Light**: Adds lighting to 3D scenes
- **Window**: Controls the output display window

---

## Converting Between Families

| From | To | Converter Node |
|------|-----|---------------|
| CHOP | TOP | CHOP to TOP |
| TOP | CHOP | TOP to CHOP |
| SOP | CHOP | SOP to CHOP |
| CHOP | SOP | CHOP to SOP |
| SOP | DAT | SOP to DAT |
| DAT | SOP | DAT to SOP |
| DAT | CHOP | DAT to CHOP |
| CHOP | DAT | CHOP to DAT |
| DAT | TOP | N/A (use Text TOP) |
| TOP | DAT | TOP to DAT |
