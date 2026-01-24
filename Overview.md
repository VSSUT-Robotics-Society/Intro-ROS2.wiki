Overview
========

Why use ROS2 instead of microcontroller-only code?
- Modularity: split robot software into independent processes (`nodes`) so
  sensors, controllers, and UIs don't crash the whole system.
- Scalability: run parts on embedded boards, laptops, or cloud nodes.
- Tooling: simulation (Gazebo), visualization (RViz/rqt), recording (rosbag),
  testing and deployment workflows are built-in.
- Hardware abstraction: reuse drivers and message formats across robots.

What this guide teaches
- The typical development flow: create a package, write Python nodes,
  run a simulator, inspect topics/services, iterate on controllers.
- Why teams move from uC firmware to ROS2: better observability,
  easier multi-process debugging, and faster integration with sensors and
  planners.

Suggested GIFs/visuals
- A small GIF showing a talker node publishing and a listener printing messages.
- A short screencast of Gazebo running the pendulum world and a node changing
  a command topic.

Next: concrete concepts on the next page: [Concepts](Concepts.md).
