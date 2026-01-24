Setup
=====

Install pointers (no long install steps here)
- ROS2 Humble (Ubuntu 22.04): https://docs.ros.org/en/humble
- ROS2 Jazzy (Ubuntu 24.04): https://docs.ros.org/en/jazzy
- Gazebo (Harmonic) and simulator docs: https://gazebosim.org/docs/harmonic/

Quick Linux commands explained
- update packages: `sudo apt update && sudo apt upgrade`
- list files: `ls -la`
- change directory: `cd ~/ros2_ws/src/`
- edit files: use a text editor like `nano`, `vim`, or VS Code

WSL tips for Windows users
- Use WSL2 with WSLg (GUI support) when you need Gazebo or RViz on Windows.
- Open the WSL distro (e.g., Ubuntu) terminal before running `ros2` commands.
- Example (from PowerShell to install WSL / Ubuntu):
```powershell
wsl --install Ubuntu-24.04
# then open the installed Ubuntu from Start Menu
```

Sourcing your environment
- After building a workspace with `colcon build`, run:
```bash
source install/setup.bash
```
so the `ros2` CLI and your packages are available in the shell.

Gazebo compatibility note
- Gazebo/library versions matter. Use the Gazebo Harmonic series that
  matches your ROS distro (see Gazebo docs linked above).

Next: learn the workflow with the sample pendulum project: [PendulumProject](PendulumProject.md).
