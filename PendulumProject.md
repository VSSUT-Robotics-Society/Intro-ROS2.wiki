Pendulum Project (motorized)
=============================

Goal
- Build and understand a minimal motorized inverted pendulum using ROS2
  and Gazebo. Focus is on the development flow, not on advanced control theory.

Project components
- `pendulum_description`: URDF/XACRO model, RViz config and URDF launch
- `pendulum_sim`: Gazebo world + model and `ros_gz` bridge config
- `pendulum_interface`: node that publishes sensor-like messages (joint states)
- `pendulum_control`: a Python node that subscribes to the state and publishes
  motor commands (simple PID controller) — assume this package is present
  and follows the runtime interfaces described in the project structure file.

High-level steps
1. Clone the project into a ROS2 workspace (`~/ros2_ws/src`)
2. Build the workspace: `colcon build` and `source install/setup.bash`
3. Launch the simulator world (example):
```bash
ros2 launch pendulum_sim gazebo.launch.py
```
Note: `gazebo.launch.py` includes the URDF launch and typically sets
`use_sim_time:=true`, so you do not need to pass that separately.
4. Inspect topics and nodes (use the bridge YAML for exact names):
```bash
ros2 topic list
ros2 node list
ros2 topic echo /joint_states
```
5. Run the controller node (in another terminal with the workspace sourced):
```bash
ros2 launch pendulum_control pid_controller.launch.py
```
If the package uses parameters, pass or edit the parameter file and
restart the node to pick up tuned PID gains.
6. Visualize system graph:
```bash
ros2 run rqt_graph rqt_graph
```

Verification checkpoints
- Gazebo opens and the pendulum model is visible and moves under gravity.
- `ros2 topic list` shows `joint_states`, `tf`/`tf_static`, and topics bridged
  from Gazebo (check `src/pendulum_sim/config/ros_gz_bridge.yaml` for exact
  names and directions).
- `/clock` is published and nodes are using simulation time when
  `use_sim_time=true`.
- `ros2 node list` shows the simulator bridge node(s) and `pendulum_control`
  once started.

Recording GIFs and screencasts
- Use a short screen recorder (e.g., OBS or `ffmpeg` CLI) to capture
  the Gazebo window, then crop and convert to a GIF for the tutorial.

Where to inspect exact runtime wiring
- `src/pendulum_description/launch/urdf.launch.py` — how `robot_description`
  and `robot_state_publisher` are launched.
- `src/pendulum_sim/launch/gazebo.launch.py` — which Gazebo arguments and
  bridge config are used.
- `src/pendulum_sim/config/ros_gz_bridge.yaml` — exact ROS↔Gazebo topic and
  service mappings (names, directions, QoS).

Notes on code compatibility
- Python examples are written to be compatible across Humble and Jazzy.
- If a Gazebo plugin or message type differs between distros, the
  Troubleshooting page lists how to check versions.

Next: try the exercises: [Exercises](Exercises.md)
