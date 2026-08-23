# Setup

Let's start by setting your system up for ROS2!

## Install Pointers

ROS2 installation links:
- **ROS2 Jazzy** (Ubuntu 24.04): https://docs.ros.org/en/jazzy
- **Gazebo Harmonic** and simulator docs: https://gazebosim.org/docs/harmonic/

> At the time of *you* reading this doc, the above software may be outdated, so use the global links to get the latest here:
> - https://www.ros.org/blog/getting-started/
> - https://gazebosim.org/docs/latest/getstarted/

## Quick Linux Commands Explained

| Command | Description |
|---------|-------------|
| `sudo apt update && sudo apt upgrade` | Update system packages |
| `ls -la` | List all files with details |
| `cd <path-to-dir>` | Change to any directory |
| `nano *.cpp` or VS Code | Edit C++ files |

## WSL Tips for Windows Users ⚠️

**Important:** ROS2 is designed to run inside WSL2 (Ubuntu), not in the Windows terminal.

- **Use WSL2 with WSLg (GUI support)** when you need Gazebo or RViz on Windows.
- **Open the WSL distro** (e.g., Ubuntu) terminal before running `ros2` commands.
- **Example:** Install WSL and Ubuntu:
  ```powershell
  wsl --install Ubuntu-24.04
  # then open the installed Ubuntu from Start Menu
  ```

## Sourcing Your Environment

After building a workspace with `colcon build`, run:
```bash
source install/setup.bash
```
This makes the `ros2` CLI and your packages available in the shell.

## Gazebo Compatibility Note ⚠️

**Gazebo/library versions matter!** Use the GazeboSim series that matches your ROS distro (see Gazebo docs linked above).

## Next Step

Learn about the sample pendulum project workflow: [PendulumProject](PendulumProject.md)!
