# Dropbear RViz Visualization

[Dropbear](https://github.com/Hyperspawn/Dropbear) › [Simulation](https://github.com/Hyperspawn/dropbear_sim) › **dropbear_rviz**

[![code: PolyForm Noncommercial](https://img.shields.io/badge/code-PolyForm%20Noncommercial%201.0-1f6feb)](LICENSE) [![assets: CC BY-NC-SA 4.0](https://img.shields.io/badge/assets-CC%20BY--NC--SA%204.0-8250df)](LICENSE-ASSETS)


This package provides RViz-based visualization and basic joint interaction for the Dropbear humanoid robot. It is primarily intended for debugging URDF integrity, exploring robot structure, and performing manual joint testing using sliders.

## Features

- ✅ Load full-body URDF of Dropbear into RViz
- ✅ Visualize all links and joints in 3D
- ✅ Use sliders to control each joint interactively
- ✅ Easily switch between simplified and granular URDF variants
- ✅ Serves as a frontend for quick mechanical tests before full ROS control pipelines are integrated

---

## Getting Started

### Prerequisites

Ensure you have [ROS 2](https://docs.ros.org/en/humble/Installation.html) (tested on Humble)

---

### Launch RViz

```bash
source install/setup.sh
ros2 launch dropbear_rviz display.launch.py
```

> You can also use the launch files from `dropbear_modular_urdf` or `dropbear_granular_urdf`.

---

### Using the Sliders

Once RViz loads:
- You will see a GUI window with sliders for each joint.
- Moving a slider updates the corresponding joint in real-time.
- Useful for checking joint limits, link connections, and TF frames.

> Make sure `robot_description` is published via the launch file, or the robot won't render.

---

## Use Cases

- 🔧 Verify mesh placements, orientations, and scales
- 🤖 Educate or demo the structure of a humanoid robot without needing simulation
- 🧪 Test new joints/subassemblies visually
- 🕹️ Prototype actuator behaviors by testing joint angles directly

---

## Troubleshooting

- **Robot doesn’t appear?**
  - Set `Fixed Frame` to `torso_base_link`
  - Add a `RobotModel` manually and set its description topic to `robot_description`

- **Meshes missing?**
  - Make sure all `mesh` paths in the URDFs use `package://` and match casing exactly

---

## Example Previews

- Full-body render
- Joint slider interaction
- Comparison between simplified and granular URDFs

---

## How it fits

Part of **Simulation** (Robot models for Isaac Lab, MuJoCo, Gazebo, RViz and ROS 2). Hub: [dropbear_sim](https://github.com/Hyperspawn/dropbear_sim). Neighbours: [dropbear_sim](https://github.com/Hyperspawn/dropbear_sim), [dropbear_urdf](https://github.com/Hyperspawn/dropbear_urdf), [dropbear_mjcf](https://github.com/Hyperspawn/dropbear_mjcf), [dropbear_gazebo](https://github.com/Hyperspawn/dropbear_gazebo), [dropbear_ros](https://github.com/Hyperspawn/dropbear_ros), [hyperspawn_isaacstack](https://github.com/Hyperspawn/hyperspawn_isaacstack), [dropbear_isaac](https://github.com/Hyperspawn/dropbear_isaac), [dropbear_rl](https://github.com/Hyperspawn/dropbear_rl).
The whole ecosystem: [Dropbear](https://github.com/Hyperspawn/Dropbear) (start there) · docs: [dropbear_docs](https://github.com/Hyperspawn/dropbear_docs).

## Licence

Code: [PolyForm Noncommercial 1.0.0](LICENSE). Everything else (CAD, models, docs, images, video, data, weights): [CC BY-NC-SA 4.0](LICENSE-ASSETS). Noncommercial use, sharing and remixing are welcome; commercial use needs a license from [Hyperspawn](https://hyperspawn.co) (priyanshu@hyperspawn.co). Files published here before 2026-11-30 keep the MIT licence they were published under (LICENSE-2025). "Dropbear" and "Hyperspawn" are trademarks: see [TRADEMARKS.md](TRADEMARKS.md).
