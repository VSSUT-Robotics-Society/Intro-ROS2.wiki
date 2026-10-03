# Exercises

These short hands-on tasks map to the 3-day schedule and include verification commands so students can confirm progress quickly.

## Exercise 1 - Hello ROS! (Day 0)

**Goal**: run talker/listener and become comfortable with the `ros2` CLI.

### Steps

1. Open a fresh terminal and source the ROS distro:
   ```bash
   # replace $ROS_DISTRO with `humble` or `jazzy` or your installed version as appropriate
   source /opt/ros/$ROS_DISTRO/setup.bash
   ```

2. Run a demo publisher:
   ```bash
   ros2 run demo_nodes_cpp talker
   ```

3. In another terminal (also sourced - see Step 1):
   ```bash
   ros2 run demo_nodes_py listener
   ```

**Verify**: you will see messages printed by the listener and can use `ros2 topic list` / `ros2 topic echo` to inspect active topics.

![Terminal window showing one ROS node publishing and one node subscriing.](assets/videos/intro-nodes.gif)

## Exercise 2 - URDF building & visualization (Day 1)

**Goal**: build the robot description (URDF/XACRO), publish `robot_description`, and visualize the model in RViz.

> **Pre-requisite(s)**: 
> - Setup your workspace:
>    ```bash
>    # This makes the workspace within /home/$USER; change location here if you want and remember the path for future.
>    mkdir ~/Intro-ROS2 && cd ~/Intro-ROS2
>    source /opt/ros/$ROS_DISTRO/setup.bash
>    ```
> - Clone this repo to a fresh workspace:
>    ```git
>    git clone https://github.com/VSSUT-Robotics-Society/Intro-ROS2.git ./src
>    ```

### Steps

1. Ensure workspace is built and sourced:
   ```bash
   colcon build --packages-select pendulum_description
   source install/setup.bash
   ```

1. Launch the URDF visualization (this publishes `robot_description`):
   ```bash
   # Usually launch files like these need to be closed using Ctrl+C (SIGINT)
   ros2 launch pendulum_description urdf.launch.py
   ```

1. Inspect topics and transforms:
   ```bash
   ros2 topic list # Verify if /joint_states is present
   ros2 run rqt_graph rqt_graph
   ```

**Verify**: RViz shows the pendulum model, `tf` frames exist, and the `joint_state_publisher_gui` moves the joint interactively.

![Multi-window setup showing RViz with URDF model loaded, RQT topic graph below, and terminal above which `joint_state_publisher_gui` window is used to move the model joints.](assets/videos/intro-urdf.gif)

## Exercise 3 - Simulator exploration (Day 2)

**Goal**: launch the pendulum world and inspect topics bridged from Gazebo.

### Steps

1. Ensure workspace is built and sourced:
   ```bash
   colcon build --packages-select pendulum_sim
   source install/setup.bash
   ```

1. Launch Gazebo with the pendulum world:
   ```bash
   ros2 launch pendulum_sim gazebo.launch.py
   ```

1. Open the menu "Apply Force Torque" on Gazebo (top-right 3-dots) and select the model.

1. Set the "link" as `pendulum_arm` and try applying some force in Y-axis (start with 100.0) and see the pendulum swing under gravity!

![Gazebo window on the left with menu open to apply forces to pendulum; RViz on right copying all movements.](assets/videos/intro-gz.gif)

**Verify**: Both Gazebo and RViz shows the pendulum model, any movements within Gazebo must show up in RViz.

### Stretch Tasks

  Use the bridge config to find exact topic names and inspect:
   ```bash
   # ROS side (list & echo)
   ros2 topic list
   ros2 topic echo /joint_states
   ```
   ```bash
   # Gazebo side (list & echo)
   gz topic -l
   gz topic -e -t /joint_states
   ```
   **Verify**: JointState messages can be seen streaming from Gazebo to ROS2 topic.

## Exercise 4 - Controller setup (Day 3)

**Goal**: Build, test and run motor controllers under open and closed loop.

### Steps:

1. Ensure workspace is built and sourced:
   ```bash
   colcon build --packages-select pendulum_controller
   source install/setup.bash
   ```

1. Launch Gazebo with the pendulum world:
   ```bash
   ros2 launch pendulum_sim gazebo.launch.py
   ```

1. Test the motor

   **Open loop** - This node applies a fixed amount of force to the joint; it has no way of knowing the effects of that force on the angle / joint state.
   ```bash
   ros2 run pendulum_controller test_motor_node
   ```
   **Verify**: The node moves the arm automatically to the right, then to the left, then stops.

1. Run the controller

   **Closed loop** - This node takes feedback from the joint state and tries to maintain Zero angle by varying the force against the joint.
   ```bash
   ros2 run pendulum_controller pid_controller_node
   ```
   **Verify**: 
   - The node now nearly "locks" the arm in upright position.

   - Test this by applying forces on the arm (see [Exercise 3](#exercise-3---simulator-exploration-day-2)); the arm should recover itself back to upright.

### Stretch Tasks

  Attempt at changing the PID gains from the node source code: `pendulum_controller/pendulum_controller/pid_controller.py`
   Re-run the controller to see what increasing/decreasing each value does.

   > **Additional knowledge:**
   >
   > PID gains can be "autotuned", i.e. the values can be found mathematically for a given system using various algorithms.
   > Look up: [PID tuning methods](https://en.wikipedia.org/wiki/PID_controller#Overview_of_tuning_methods)

   **NOTE**: There is no *ideal* set of gains for any PID controller, we always have to find a balance between **disturbance rejection** and **setpoint tracking**, i.e. a "better" tracker is usually *worse* at rejecting disturbances.
   
   Any tuning methods get us ~90% there, but the "perfect tuning" is dependent on what the application prioritizes more.

## Additional Branches!
Check out other versions of the same concept (Same commands apply for all):
```bash
# This form of pendulum uses a motor to rotate the entire pendulum around.
git checkout -b Furuta-Pendulum
```
```bash
# This form of pendulum uses a linear rail to accelerate to the desired position.
git checkout -b inv-pendulum
```
---
For more documentation and detailed steps of *how this was made*, the thinking process of it and more are present within [PendulumProject](PendulumProject).
