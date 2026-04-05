# TouchDesigner Glossary

**Operator (OP)**: A node in the network. The basic building block of TouchDesigner. Each operator performs one function.

**Network**: The visual graph of connected operators. Data flows left to right through wires.

**Wire**: A connection between two operators. Carries data from one node's output to another's input.

**Cook**: When an operator processes its inputs and generates output. TouchDesigner "cooks" the network every frame.

**Frame**: One cycle of the cook loop. At 60 FPS, operators cook 60 times per second.

**Channel**: A named stream of numbers in a CHOP. Like a variable that changes over time. Audio has two channels (left/right).

**Sample**: A single value in a channel at a specific point. A channel is a series of samples.

**Pixel**: A single color value in a TOP. TOPs are grids of pixels (textures).

**Resolution**: The width x height of a TOP in pixels.

**Polygon**: A face of 3D geometry in a SOP, made up of connected points.

**Point**: A position in 3D space (x, y, z) in a SOP.

**Parameter**: A setting on an operator that controls its behavior. Visible in the Parameter panel.

**Expression**: Python code typed into a parameter field. Evaluated every frame. Example: `me.time.seconds`

**Export**: A way to drive a parameter from a CHOP channel. The CHOP value continuously updates the parameter.

**Reference**: A Python expression that reads a value from another operator. Example: `op('circle1')['radius']`

**Bypass**: Disabling an operator so data passes through unchanged. Useful for A/B testing effects.

**Lock**: Freezing an operator's output so it doesn't recook. Saves performance.

**Viewer**: The visual preview of an operator's output shown on the node or in a floating window.

**OP Create Dialog**: The panel for adding new operators. Opened with `Tab` or double-click.

**Perform Mode**: Full-screen output mode for final presentations/installations. Press `F1` or `Esc` to toggle.

**Component (COMP)**: A container that holds a sub-network of operators. Like a function or module in code.

**Base COMP**: A generic container component. The most commonly used COMP for organizing networks.

**Time COMP**: Controls the timeline — frame rate, length, looping.

**TOX**: A saved component file (.tox). Can be imported into any TouchDesigner project. Like a library/package.

**TOE**: A TouchDesigner project file (.toe). The main save format.

**Palette**: A built-in library of pre-made components that ship with TouchDesigner.
