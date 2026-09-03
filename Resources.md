# Resources

## Official Documentation

| Resource | Description |
|----------|-------------|
| ROS2 Docs Index | https://docs.ros.org |
| ROS2 Jazzy (24.04) | https://docs.ros.org/en/jazzy/Installation.html |
| GazeboSim | https://gazebosim.org |

## Tutorials & Examples

| Resource | Description |
|----------|-------------|
| ROS2 Tutorials | https://docs.ros.org/en/latest/Tutorials.html |
| demo_nodes_py | Useful to test with installed packages |

## Tools for Screencasts & GIFs

| Tool | Purpose |
|------|---------|
| ffmpeg (CLI) | Capture or convert recordings to GIFs |
| OBS Studio | (*Relatively*) Easy to use screen recorder |

## Recommended Reading

- ROS2 concept guides and message definitions in the official docs.

## Extras: Helpful commands!

Remembering all ROS2 commands is pretty hard, and **that's fine!**
Hence, we have curated a file that provides shortcuts to those hard-to-remember commands. The *aliases* are as such:

| Alias Name | Description |
|------------|-------------|
| src | Sources the current workspace. |
| topics | Lists all topics currently active within `ROS2` context. |
| nodes | Lists all active nodes within current `ROS2` context. |
| teleop | Runs `teleop_twist_keyboard` package. |
| ctrllers / control | Lists all controllers under `ROS2_Control` context. |
| hrdware / hardware` | Lists all hardware interfaces under `ROS2_Control` context. |
| ros_reboot | `Force restarts core ROS2`. Use only when the issue is seen after long runtime. |
| gz_reboot | `Force restarts GazeboSim.` Use only when Gazebo glitches are seen. |

Some interactive commands are also added for convenience, like:

| Commands | Description | Catch / Features |
|----------|-------------|------------------|
| build | Re-builds (or builds) your package from scratch, so no cache are leftover. | Checks for `src/` directory, so ensure running `ls` on the terminal shows that folder. |
| rospkg | Interactive ROS2 package builder; Answer the questions, and get the pkg. | Checks for `src/` directory and places packages there *by default*. So ensure above conditions are satisfied for this as well. |

**Instructions to set up:**
---
1. Copy [.ros_aliases](https://github.com/VSSUT-Robotics-Society/Intro-ROS2/blob/main/.ros_aliases) to home directory (call `cd` to get there).
1. Source the file in `.bashrc` (or run the command below)
    ```bash
    echo "source ~/.ros_aliases" >> ~/.bashrc
    ```
1. Source `.bashrc` again (`source ~/.bashrc`) or close and re-open terminal.