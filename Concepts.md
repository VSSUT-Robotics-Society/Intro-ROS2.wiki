# Concepts

ROS2 is built from several fundamental components that work together to create robot systems.

## Core Components

| Component | Description | Example |
|-----------|-------------|---------|
| **Nodes** | Independent processes that perform computation | A sensor node reads hardware and publishes messages |
| **Topics** | Asynchronous pub/sub channels for streaming data | Sensor readings are published to topics |
| **Services** | Synchronous request/response APIs for configuration or queries | Get robot status, set parameters |
| **Actions** | Long-running requests with feedback (for time-consuming goals) | Move-to-position with progress updates |
| **Parameters** | Runtime configuration values attached to nodes | Sensor sensitivity settings |
| **Messages** | Typed data schema used on topics and services | JSON or structured data format |
| **Packages & Workspaces** | How code is organized and built (`ament`, `colcon`) | Organizing your robot's source code |

## Quick Commands

### Inspecting Topics
```bash
# List all available topics
ros2 topic list

# Echo a specific topic to see its messages
ros2 topic echo /chatter
```

### Running Demo Nodes
```bash
# Run example Python demo nodes
ros2 run demo_nodes_py talker
ros2 run demo_nodes_py listener
```

### Creating and Building Packages
```bash
# Create a simple Python package
ros2 pkg create --build-type ament_python my_pkg

# Build your entire workspace
colcon build

# Source the setup file to activate packages
source install/setup.bash
```

## Visual Learning

> **Note: Visual Learning**
> - GIFs and screencasts illustrate commands and simulator interactions.
> - These are available on each page for hands-on learning.

## WSL Notes (Windows Users) ⚠️

**Important:** ROS2 is designed to run inside WSL2 (Ubuntu), not in the Windows terminal.

- **Run ROS2 inside WSL2 (Ubuntu)** and use WSLg for GUI apps.
- **Common pitfall:** Opening a Windows terminal and typing ROS commands without starting WSL. If you're on Windows, remember to open a WSL shell (e.g., Ubuntu) before running `ros2`.

## Next Step

Learn about [Setup](Setup.md) links and short Linux/WSL command explanations!
