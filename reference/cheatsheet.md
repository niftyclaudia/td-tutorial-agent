# TouchDesigner Cheatsheet

## Navigation
| Action | Shortcut |
|--------|----------|
| Pan network | Middle-mouse drag / Alt + left-click drag |
| Zoom | Scroll wheel |
| Fit all nodes in view | `H` |
| Open OP Create Dialog | `Tab` or double-click background |
| Toggle parameters | `P` |
| View node output | Middle-click node |
| Dive into COMP | Double-click node |
| Go up one level | `U` |

## Node Operations
| Action | Shortcut |
|--------|----------|
| Delete selected | `Delete` / `Backspace` |
| Copy | `Cmd + C` |
| Paste | `Cmd + V` |
| Duplicate | `Cmd + D` |
| Rename node | Click node name |
| Bypass node | Click the bypass flag (circle icon) |
| Lock node | Click the lock flag |
| Connect nodes | Drag from right edge to left edge of another node |
| Disconnect | Click wire, press `Delete` |

## Operator Families
| Family | Color | Data Type | Key Use |
|--------|-------|-----------|---------|
| CHOP | Green | Number channels | Audio, motion, control signals |
| TOP | Purple | 2D textures | Images, video, GPU effects |
| SOP | Blue | 3D geometry | Meshes, points, polygons |
| DAT | Teal | Text/tables | Scripts, data, config |
| COMP | Grey | Components | Containers, UI, scenes |

## Common Operators
**TOPs**: Circle, Noise, Blur, Level, Composite, Ramp, Movie File In, Render
**CHOPs**: Noise, LFO, Audio Device In, Math, Filter, Trigger, Constant
**SOPs**: Sphere, Box, Grid, Noise, Transform, Merge
**DATs**: Text, Table, CHOP Execute, Script
**COMPs**: Container, Base, Geometry, Camera, Light

## Parameter Tricks
- **Right-click a parameter** for options (expressions, export, etc.)
- **Drag a parameter label** to another to create a reference
- **Type Python expressions** in parameter fields: `me.time.seconds`, `absTime.frame`
- **Use `op('nodename')['channelname']`** to reference CHOP values in parameters

## Timeline
| Action | Shortcut |
|--------|----------|
| Play/Pause | `Spacebar` (only when timeline is focused) |
| Go to frame 1 | `Home` |
| Step forward | Right arrow |
| Step backward | Left arrow |
