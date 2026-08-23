# Overview

Why use ROS2 instead of microcontroller-only code?
---
- **Modularity:** Split robot software into independent processes (`nodes`) so
  sensors, controllers, and UIs don't crash the whole system.
- **Scalability:** Run parts on embedded boards, laptops, or cloud nodes.
- **Tooling:** Simulation (Gazebo), visualization (RViz/rqt), recording (rosbag), testing and deployment workflows are built-in.
- **Hardware abstraction:** Reuse drivers and message formats across robots.

What this guide teaches
---
- **The typical development flow:** Create a package, write Python nodes,
  run a simulator, inspect topics/services, iterate on controllers.
- **Why teams move from uC firmware to ROS2:** Better observability, easier multi-process debugging, and faster integration with sensors and planners.

## Visual Learning

> **Suggested GIFs/visuals**
> - A small GIF showing a talker node publishing and a listener printing messages.
> - A short screencast of Gazebo running the pendulum world and a node changing a command topic.

## Next Step

Learn concrete [concepts](Concepts.md) on the next page!
