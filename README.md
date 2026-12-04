# Godot Third-Person Controller

A lightweight third-person character controller template for Godot 4. It includes responsive movement, jumping, camera orbit controls, camera zoom, and an animation-ready player setup.

## Features

- Walk and run movement
- Jumping and gravity
- Camera-relative movement
- Mouse-controlled third-person camera
- Configurable camera distance and zoom limits
- Optional field-of-view change while running
- Floor snapping and smooth character rotation
- Blend-based idle, walk, run, and air animations

## Controls

| Action | Default input |
|---|---|
| Move forward | `W` |
| Move backward | `S` |
| Move left | `A` |
| Move right | `D` |
| Run | `Shift` |
| Jump | `Space` |
| Zoom in | `Mouse wheel up` |
| Zoom out | `Mouse wheel down` |
| Reset zoom | `Middle mouse button` |
| Orbit camera | Mouse movement |

## Getting Started

1. Install [Godot Engine](https://godotengine.org/download/)
2. Clone the repository:

   ```bash
   git clone https://github.com/duran55/Godot-Third-Person-Controller.git
   ```

3. Open `project.godot` in the Godot editor.
4. Run the project. The main scene is `Scenes/Levels/prototype.tscn`.

## Project Structure

```text
Scenes/
├── Characters/
│   └── player.tscn          # Player character, camera, and animation setup
└── Levels/
    └── prototype.tscn       # Main runnable prototype level
Scripts/
└── Characters/
    ├── Player.gd            # Movement, jumping, gravity, and animation logic
    └── SpringArmPivot.gd    # Camera rotation, zoom, and FOV behavior
Assets/                      # Models and supporting project assets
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
- `camera_distance_min` — Minimum zoom distance
- `camera_distance_max` — Maximum zoom distance
- `camera_distance_default` — Initial camera distance
- `camera_zoom_step` — Distance changed by each zoom action

## Compatibility

- Godot 4.3+
- Forward Plus renderer
- GDScript

## Credits

Original author: WaffleAWT

## License

This project is available under the MIT License. See [LICENSE.txt](LICENSE.txt) for details.
