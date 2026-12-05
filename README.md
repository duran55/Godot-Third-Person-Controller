# Godot Third Person Controller

A lightweight third-person character controller template for Godot 4. It includes camera-relative movement, mouse and gamepad camera controls, configurable zoom, jumping, and blend-based character animations.

## Features

- Walk and run movement
- Jumping and gravity
- Camera-relative movement
- Mouse and right-stick camera control
- Configurable camera distance and zoom limits
- Optional field-of-view change while running
- Floor snapping and smooth character rotation
- Blend-based idle, walk, run, and air animations

## Controls

| Action | Keyboard / mouse | Gamepad |
|---|---|---|
| Move | `W`, `A`, `S`, `D` | Left stick |
| Walk | `Shift` | — |
| Jump | `Space` | — |
| Zoom in | Mouse wheel up | — |
| Zoom out | Mouse wheel down | — |
| Reset zoom | Middle mouse button | — |
| Orbit camera | Mouse movement | Right stick |
| Quit | `Escape` | — |

## Getting Started

1. Install [Godot Engine](https://godotengine.org/download/)
2. Clone the repository:

   ```bash
   git clone https://github.com/duran55/Godot-Third-Person-Controller.git
   ```

3. Open `project.godot` in the Godot editor.
4. Run the project. The main scene is `Scenes/Levels/Main.tscn`.

## Project Structure

```text
Scenes/
├── Characters/
│   └── Player.tscn
└── Levels/
    └── Main.tscn
Scripts/
└── Characters/
    ├── Player.gd
    └── SpringArmPivot.gd
Assets/
```

## Configuration

Movement and camera behavior are exposed as exported variables in the Godot inspector.

### Player Movement

- `walk_speed` — Walking movement speed
- `run_speed` — Running movement speed
- `jump_strength` — Initial vertical jump velocity
- `gravity` — Downward acceleration

### Camera

- `change_fov_on_run` — Enable or disable run FOV changes
- `normal_fov` — Camera FOV when walking or airborne
- `run_fov` — Camera FOV while running on the ground
- `camera_zoom_enabled` — Enable or disable camera zoom controls
- `camera_distance_min` — Minimum zoom distance
- `camera_distance_max` — Maximum zoom distance
- `camera_distance_default` — Initial camera distance
- `camera_zoom_step` — Distance changed by each zoom action
- `mouse_sense` — Mouse camera sensitivity
- `controller_sense` — Gamepad right-stick camera sensitivity
- `look_acceleration` — Gamepad camera smoothing

## Compatibility

- Godot 4.4+
- Forward Plus renderer
- GDScript

## Credits

Original author: WaffleAWT

## License

This project is available under the MIT License. See [LICENSE.txt](LICENSE.txt) for details.
