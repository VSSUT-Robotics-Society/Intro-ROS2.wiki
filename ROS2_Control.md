# ROS2 Control!
## Concepts
### Where?
**ROS2 Control** generally sits *between* ROS2 (or software) side and Hardware side. It's overall job is to **generalize** capabilites provided by any hardware, so software doesn't have to adapt to a particular one.

Think of it this way: The same "Chrome" can run on devices from your mobile all the way to Laptops and PCs.

### Who?
**ROS2 Control** is a framework allowing unification of any hardware to common software.

This means you can write *generic algorithms* (called `controller`s) that use `controller manager` to talk with any hardware that provides the required capabilites. 

### Why?
*This is what stubbed me the most.* We are *allowed* to write custom nodes and topics for the specific hardware we're using, and it'll work just fine.

> But this *comes at a cost*: For any team like ours who specializes in various robots types, this means **re-writing everything everytime** even one component changes. This also makes upgrading a **nightmare** (you can see that very clearly with [Omni-Bot](https://github.com/RockOnJeet/Omni-Bot/branches) branches)

Implementing ROS2 control here allows us to follow a **strict format** of raw data conversion, so we know no other systems *except hardware-to-software parts* need to be changed. The software gets the same data, irrespective of whether it was from Gazebo or an Arduino.

### Let's understand it
In order to handle this many responsibilities, the structure is broadly divided into 4 parts:

![ROS2 Control architecture flowchart](assets/ros2_ctrl_architecture.png)

| Component | Description | Example |
|-----------|-------------|---------|
| **Hardware Plugin** | Different hardware has different requirements to communicate; the plugin acts as a "translator" to convert them to ros2_control interfaces | Arduino sends raw data via serial, plugin collects it and groups it under an interface. |
| **Resource Manager** | Manages all hardware plugins, collects and exposes which interfaces are available to use. | If a sensor and an actuator is present, RM advertises one state and one command interface. |
| **Controller Manager** | Manages all controllers and ensures de-duplication of resources | Loads controllers like PID, controls lifecycle and current status. |
| **Controllers** | Acts as the "translator" to convert ros2_control **interfaces to ROS2 Topics** (or sometimes **more interfaces** to talk with other controllers) | Forward-passthrough, PID, etc. |

And all hardware capabilities are grouped into:
- **State Interface:** All forms of inputs coming from Hardware.
- **Command Interface:** All controllable outputs to Hardware.

> The most common values that can be set within the interface are `position`, `velocity` and `effort`, although custom ones can be set up and used if needed.

### Implement it already!

> **Pre-requisite(s):**
> 
> For a better intuition, we build upon the [Inverted Pendulum](https://github.com/VSSUT-Robotics-Society/Intro-ROS2) project. So:
> - Complete all [Exercises](Exercises) to start from a common point.
> - As usual, source the directory and build it once:
>   ```bash
>   colcon build --symlink-install && source install/setup.bash
>   ```

#### Exercise A: Clean out existing method(s)
---
1. Let's strip out the topics from Gazebo native plugins, as ROS2 Control doesn't need those. Modify [ros_gz_bridge.yaml](https://github.com/VSSUT-Robotics-Society/Intro-ROS2/blob/main/pendulum_sim/config/ros_gz_bridge.yaml):
    ```diff
    ## Joint states (unidirectional from Gazebo -> ROS)
    - - ros_topic_name: "joint_states"
    -   gz_topic_name: "joint_states"
    -   ros_type_name: "sensor_msgs/msg/JointState"
    -   gz_type_name: "gz.msgs.Model"
    -   direction: GZ_TO_ROS
    -   lazy: false
    ```
    ```diff
    ## Joint Command (force control)
    # UNIDIRECTIONAL: allows ROS to send joint commands to Gazebo
    - - ros_topic_name: "joint_control"
    -   gz_topic_name: "/model/Pendulum/joint/base_joint/cmd_force"
    -   ros_type_name: "std_msgs/msg/Float64"
    -   gz_type_name: "gz.msgs.Double"
    -   direction: ROS_TO_GZ
    -   lazy: false
    ```

1. To start, we need to define which joint(s) the interfaces should belong to. Modify [robot.urdf.xacro](https://github.com/VSSUT-Robotics-Society/Intro-ROS2/blob/main/pendulum_description/description/robot.urdf.xacro):
    ```diff
    <?xml version="1.0"?>
    <robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="pendulum">
      <xacro:include filename="inertial_macros.xacro" />
    - <xacro:include filename="gazebo.xacro" />
    + <xacro:include filename="ros2_control.xacro" />

    <!-- Variables -->
    <xacro:property name="pendulum_height" value="0.5" />
    ```

1. Launch Gazebo with the pendulum world (and ros2 control):
    ```bash
    ros2 launch pendulum_sim gazebo.launch.py
    ```

    **Verify:** 
    - Both Gazebo and RViz shows the pendulum model (RViz **SHOULD** look weird, as no `/joint_states` has been published yet) 
    - Run command:

        ```bash
        ros2 control list_hardware_interfaces
        ```
        to see something similar to:
        ```
        command interfaces
            base_joint/effort [available] [unclaimed]
        state interfaces
            base_joint/position
        ```
        > **Note:** The command interface should be **available** and **unclaimed** for any future controllers to claim.

#### Exercise B: Setup the controllers
---
1. Now modify [gazebo.launch.py](https://github.com/VSSUT-Robotics-Society/Intro-ROS2/blob/main/pendulum_sim/launch/gazebo.launch.py) to start the controllers:
    ```diff
    # Launch!
    return LaunchDescription([
        # Arguments
        world_arg,

        # Actions
        desc_file,
        gz_sim_launch,
        spawn_entity,
        ros_gz_bridge,
    +   joint_state_broadcaster, 
    +   effort_controller 
    ])
    ```
    **Verify:** 
    - Both Gazebo and RViz shows the pendulum model (This time RViz should be fixed) 
    - Run command:

        ```bash
        ros2 control list_hardware_interfaces
        ```
        to see something the previous `command interface` to be claimed:
        ```
        command interfaces
            base_joint/effort [available] [claimed]
        state interfaces
            base_joint/position

        ```
    - Now check:
        ```bash
        ros2 control list_controllers
        ```
        to see two controllers we just added:
        ```bash
        joint_state_broadcaster joint_state_broadcaster/JointStateBroadcaster        active
        effort_controller       forward_command_controller/ForwardCommandController  active

        ```

#### Exercise C: Setup the *feedback* controller
---
1. Now the controllers we spawned aren't actually *feedback ones*, but rather *forwarding* data to/from topics. So let's map the topics again to our existing PID node. As topic is now `Float64MultiArray` instead of `Float64`, modify [pid_controller.py](https://github.com/VSSUT-Robotics-Society/Intro-ROS2/blob/main/pendulum_controller/pendulum_controller/pid_controller.py):
    ```diff
    from sensor_msgs.msg import JointState
    - from std_msgs.msg import Bool, Float64
    + from std_msgs.msg import Bool, Float64MultiArray 
    import math
    ```
    ```diff
    # Publisher for joint control commands
    self.publisher = self.create_publisher(
    -   Float64,
    +   Float64MultiArray,
        '/joint_control',
        10
    )
    # Message to publish control commands
    - self.cmd = Float64()
    + self.cmd = Float64MultiArray()
    ```
    ```diff
    # Log the computed control outputs for debugging
    self.get_logger().info(
        f'Error Bob: {error_bob:.4f}, Control Bob: {control_bob:.4f}')

    # Publish control outputs to appropriate topics
    - self.cmd.data = control_bob
    + self.cmd.data = [control_bob]
    self.publisher.publish(self.cmd)
    ```

1. Launch Gazebo with the pendulum world:
   ```bash
   ros2 launch pendulum_sim gazebo.launch.py
   ```

1. Test the motor

    > **Pre-requisite(s):**
    >
    > - You must perform the same changes as above (ie. changing `Float64` --> `Float64MultiArray` and updating the values being sent to a list)
    > - **This is meant as an assignment, you are allowed to skip this step otherwise.**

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
   - Identical results to [Exercise 4](Exercises#exercise-4---controller-setup-day-3).

   - Test this by applying forces on the arm (see [Exercise 3](Exercises#exercise-3---simulator-exploration-day-2)); the arm should recover itself back to upright.

### Additional Branches!
---
Check out the overall project's state after performing all the above changes here:
```bash
git checkout -b all-ros
```
---
For more documentation and detailed steps for setting up custom plugins, interfaces, and controllers: Check out [ROS2_Control_Advanced](ROS2_Control_Advanced).

### Debugging? (Hardest part tbh)
As ROS2 Control:
- Has many moving parts,
- Handles multitude of files,
- And generally hard to trace and debug;

It could be provided an *entire file* just to find all forms of errors that could arise for any moment. But the **silver lining**
is that many of those can be avoided by following a path:
- Start from the hardware plugins and move up once checked and verified.
- `ros2 control list_hardware_components` helps knowing whether the hardware plugin/component was loaded at all and which lifecycle state it's currently in.
- `ros2 control list_hardware_interfaces` helps knowing which hardware interfaces were made available by RM, and which ones are claimed by controllers.
- `ros2 control list_controllers` helps knowing all controllers were loaded and their lifecycle state at that moment.

| Observation | Start looking at |
|---|---|
| Hardware component missing/inactive | Hardware plugin, `<ros2_control>`, Gazebo plugin |
| Expected interface missing | Joint/interface definitions and hardware component |
| Interface exists but controller isn't active | Controller configuration/spawner |
| Controller active but command interface unclaimed | Controller's interface configuration/claims |
| Controller active + interface claimed, but joint doesn't move | Command topic → controller → `write()` → Gazebo |
| Joint moves but `/joint_states` doesn't update | `read()` → state interface → broadcaster |

**Overall debugging tips:**
- Ensure all **file syntax are supported** for that particular version,
- File paths are correctly provided.
