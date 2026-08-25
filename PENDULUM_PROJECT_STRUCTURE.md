> ## DEPRECATED: See [Home](Home.md)
---

# Inverted Pendulum - Project Structure and Runtime Interfaces

This document explains the layout and runtime interfaces of the source tree under `src/` for the inverted-pendulum project. It is intended for students and professionals who need a quick mental model of the packages, important files, parameters, and the ROS/Gazebo topics, services and nodes involved.

**Project Overview**
- **Location:** `src/` - contains two ROS packages: `pendulum_description` and `pendulum_sim`.
- **Purpose:** `pendulum_description` holds the robot model (URDF/XACRO), RViz configuration and a URDF launch; `pendulum_sim` holds simulation launch files and bridge/config for ROS↔Gazebo (ros_gz).

**Top-level packages in `src/`**
- `pendulum_description`:
  - `package.xml`, `setup.py`, `setup.cfg` - package metadata and Python packaging.
  - `description/` - contains robot model files:
    - `robot.urdf.xacro` - main robot description as a XACRO/URDF template.
    - `gazebo.xacro` - Gazebo-specific model additions (sensors, plugins, collision/visual overrides).
    - `inertial_macros.xacro` - reusable inertial parameter macros used by the URDF.
  - `launch/urdf.launch.py` - launch file to publish the `robot_description` and start visualization (usually `robot_state_publisher` and optionally `rviz2`). Check the file for exact node names and parameters.
  - `config/rviz/urdf_view.rviz` - RViz workspace preconfigured for visualizing the URDF.
  - `pendulum_description/` (Python package) - runtime helpers or package exports (if present).
  - `test/` - style and packaging tests (flake8, pep257, copyright checks).

- `pendulum_sim`:
  - `package.xml`, `setup.py`, `setup.cfg` - package metadata.
  - `launch/gazebo.launch.py` - starts the simulator and spawns the pendulum model into the world.
  - `config/ros_gz_bridge.yaml` - mapping configuration for `ros_gz` / `ros_gz_bridge` (topic/service translations between ROS 2 and Gazebo/GZ middleware).
  - `pendulum_sim/` (Python package) - simulation-related Python nodes or helpers (if present).
  - `test/` - style and packaging tests.

**Key files to inspect for runtime details**
- `launch/*.launch.py` in each package - shows exact nodes launched, parameters set, and remappings.
- `description/*.xacro` and `description/*.urdf.xacro` - define joint names, link frames, transmissions, sensors, inertial properties, and plugin tags.
- `config/ros_gz_bridge.yaml` - lists topic and service translations between ROS 2 and Gazebo; useful to find simulated topic names.

**Important Parameters (where defined & how used)**
- `robot_description` (typically set by the URDF/`xacro` launch) - central URDF string consumed by `robot_state_publisher`, controllers, and visualizers.
- `use_sim_time` (often set to `true` in simulation launches) - causes ROS 2 nodes to use the simulator clock (`/clock`).
- ros_gz/bridge parameters (in `ros_gz_bridge.yaml`) - topic/service mappings, QoS, and name prefixes. Inspect this YAML for the exact ROS topic namespace and directions (ROS->GZ or GZ->ROS).
- Any node-specific parameters (initial joint positions, PID gains, controller configs) - defined in launch args or additional config files; check `launch/` and package `config/` folders.

**Topics you will commonly see (check `ros_gz_bridge.yaml` and `launch` for exact names)**
- `/clock` - simulator time (published by Gazebo/GZ when `use_sim_time=true`).
- `tf` and `tf_static` - transforms from `robot_state_publisher`.
- `joint_states` - published by the joint state publisher or `ros_gz` bridge from simulation.
- Simulation-to-ROS topics via ros_gz bridge - e.g., sensor topics (camera, imu), contact or model state topics. Exact names and directions are in `config/ros_gz_bridge.yaml`.

**Typical Services**
- Entity management services from Gazebo/GZ (spawn/delete entities) - commonly exposed through the bridge; exact service names appear in `ros_gz_bridge.yaml` or are visible when running `ros2 service list`.
- `spawn_entity` / `delete_entity` / `reset_simulation` (or equivalent) - used to insert or reset the model in the simulation.

**Actions**
- This repository, as structured, does not explicitly list any action servers in the source tree. If higher-level controllers use actions, check `pendulum_sim/` Python modules or external controller packages.

**Nodes likely involved (look in each `launch`/package for exact node names)**
- `robot_state_publisher` - publishes transforms from `robot_description`.
- `joint_state_publisher` or `joint_state_publisher_gui` - for non-simulated joint state publishing (if used for visualization).
- `ros_gz` / `ros_gz_bridge` nodes - bridge between Gazebo/GZ topics/services and ROS 2.
- Gazebo server and client processes - not ROS 2 nodes but started via the launch file; they publish `/clock` and the GZ topics that get bridged.
- `rviz2` (optional) - visualizer when `urdf.launch.py` is used.
- Controllers and plugins - controller manager or plugin nodes could be present if `ros2_control` is used; examine XACRO/plugin tags and `launch` files to confirm.

**Where to find exact names and runtime wiring**
- For precise topic/service names, node names, and parameter values, open the following files:
  - [src/pendulum_description/launch/urdf.launch.py](src/pendulum_description/launch/urdf.launch.py)
  - [src/pendulum_description/description/robot.urdf.xacro](src/pendulum_description/description/robot.urdf.xacro)
  - [src/pendulum_description/description/gazebo.xacro](src/pendulum_description/description/gazebo.xacro)
  - [src/pendulum_sim/launch/gazebo.launch.py](src/pendulum_sim/launch/gazebo.launch.py)
  - [src/pendulum_sim/config/ros_gz_bridge.yaml](src/pendulum_sim/config/ros_gz_bridge.yaml)

**Quick run notes (common steps)**
1. Source the workspace or install overlay (example):
   - `source install/local_setup.bash` (after building with colcon)
2. Launch the simulation:
   - `ros2 launch pendulum_sim gazebo.launch.py` (open the file to confirm exact command)
3. Launch the URDF/visualization (in another terminal):
   - `ros2 launch pendulum_description urdf.launch.py`
4. Inspect runtime topics and services:
   - `ros2 topic list`, `ros2 service list`, `ros2 node list`, `ros2 param list <node>`

**Teaching notes & suggestions**
- Use the URDF/XACRO files to teach robot modeling: frames, inertial parameters, transmission and plugin tags.
- Use the `ros_gz_bridge.yaml` to show ROS↔sim topic mapping and QoS considerations in simulation.
- Demonstrate `use_sim_time` and `/clock` influence on ROS nodes and logging.
- Show `robot_state_publisher` + `joint_states` → `tf` pipeline and how controllers read `joint_states`.

If you'd like, I can: (a) extract and list the exact topic/service names from the launch and bridge YAML files, or (b) add a short quickstart section with exact `ros2 launch` commands based on those files. Tell me which you prefer.

---
Document created: `src/PENDULUM_PROJECT_STRUCTURE.md`

**Quickstart: Launch files & args**

- `urdf.launch.py` - [src/pendulum_description/launch/urdf.launch.py](src/pendulum_description/launch/urdf.launch.py#L1-L200):
  - Purpose: publish `robot_description`, start `robot_state_publisher`, optionally start `rviz2` and `joint_state_publisher_gui`.
  - Launch arguments (defaults shown):
    - **use_sim_time:** `false` - Tell nodes to use simulation time (`/clock`).
    - **use_rviz:** `true` - Start `rviz2` with the provided RViz config.
    - **use_joint_state_publisher_gui:** `true` - Start the `joint_state_publisher_gui` node for manual joint control.
    - **use_rviz_path:** (path) - Default is the package RViz config at `config/rviz/urdf_view.rviz`.
  - Example invocations:

```bash
ros2 launch pendulum_description urdf.launch.py
ros2 launch pendulum_description urdf.launch.py use_sim_time:=true use_rviz:=false
ros2 launch pendulum_description urdf.launch.py use_joint_state_publisher_gui:=false use_rviz_path:=$(ros2 pkg prefix pendulum_description)/share/pendulum_description/config/rviz/urdf_view.rviz
```

- `gazebo.launch.py` - [src/pendulum_sim/launch/gazebo.launch.py](src/pendulum_sim/launch/gazebo.launch.py#L1-L200):
  - Purpose: start Gazebo/GZ simulator, include the URDF launch (published with `use_sim_time=true`), spawn the `Pendulum` entity, and start the `ros_gz_bridge` with the repository config file.
  - Launch arguments (defaults shown):
    - **world:** `empty.sdf` - Optional world file (SDF/WORLD). If left default, an empty world is used.
  - Bridge config (fixed in this launch): [src/pendulum_sim/config/ros_gz_bridge.yaml](src/pendulum_sim/config/ros_gz_bridge.yaml#L1-L200)
  - Example invocations:

```bash
ros2 launch pendulum_sim gazebo.launch.py
ros2 launch pendulum_sim gazebo.launch.py world:=my_world.sdf
```

Notes on passing parameters and behavior:
- The `gazebo.launch.py` includes `urdf.launch.py` and forces `use_sim_time:=true` there - you do not need to pass `use_sim_time` separately when launching Gazebo.
- To change bridge mappings or add topics, edit [src/pendulum_sim/config/ros_gz_bridge.yaml](src/pendulum_sim/config/ros_gz_bridge.yaml#L1-L200) and then relaunch the bridge. The YAML defines entries like `clock`, `joint_states`, and `cmd_vel` with direction (GZ_TO_ROS, BIDIRECTIONAL) and message types.

Inspect runtime names:
- After launching, run these to inspect active entities:

```bash
ros2 node list
ros2 topic list
ros2 service list
ros2 param list <node_name>
```

If you want, I can now extract the exact topic/service names from the bridge YAML and the spawn arguments to list them explicitly, or create a short `README` with these quickstart commands and troubleshooting tips.
