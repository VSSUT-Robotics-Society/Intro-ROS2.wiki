# 🚀 Welcome to the Intro-ROS2 Learning Wiki!

This is a short, visual, hands-on guide designed for undergraduates with basic Arduino and Python exposure who are new to Linux and ROS2.

## Overview

This wiki uses a single sample project (a motorized inverted pendulum) to teach the typical robot development flow with ROS2, why teams move from microcontroller-only designs to ROS, and what the extra pieces (simulation, launch systems, message types, tooling) actually solve.

Quick snapshot
---
- **Audience:** Undergraduates familiar with basic Python and embedded C/Cpp.
- **Duration:** 3 days (bare-minimum, hands-on track)
- **Language:** Python-first examples (C++ notes where needed)
- **Distros:** examples work on Ubuntu 24.04 / ROS2 (Jazzy) and are compatible with Ubuntu 22.04 / ROS2 Humble where noted.
- **Simulation:** Gazebo (Harmonic) included for visual learning.

Steps to Follow
---
- [Overview](Overview): Why ROS2, architecture, and the big picture
- [Concepts](Concepts): Nodes, topics, services, actions, packages
- [Setup](Setup): Links to installers, quick Linux/WSL command notes
- [PendulumProject](PendulumProject): the sample project walkthrough
- [Exercises](Exercises): Short practical tasks and verification steps
- [Troubleshooting](Troubleshooting): Common issues and fixes
- [Resources](Resources): Official docs, tutorials and GIFs

## How We'll Use 3 Days

- **Day 1** - Install ROS2, learn basics, run simple talker/listener, learn CLI
- **Day 2** - Run the pendulum simulation in Gazebo, inspect topics/services
- **Day 3** - Implement a simple controller (PID), visualize and record a GIF

## Visual Learners

Each page suggests short screencasts or GIFs to illustrate the commands and simulator interactions.

![Gazebo window on left showing a swinging pendulum; RViz window on right copying all movements.](assets/videos/intro-pendulum.gif)

## Next Step

Open the **[Overview](Overview)** to get the big picture!