# Troubleshooting Q&A

## Common Issues

### I can't find `ros2` in my terminal

**Problem**: You don't see the `ros2` command when you try to run it.

**Solution**:
1. Did you source your ROS install? Run: `source /opt/ros/<distro>/setup.bash`
2. Check which distro is active: `echo $ROS_DISTRO`

### Build failures with `colcon`

**Problem**: You're getting errors when running `colcon build`.

**Solution**:
1. Re-run with more output: `colcon build --event-handlers console_cohesion+`
2. Verify package manifests are valid and that `setup.py`/`package.xml` files match

### Gazebo won't start or crashes

**Problem**: Gazebo fails to launch or crashes immediately.

**Solution**:
1. Check Gazebo/GPU drivers are installed correctly
2. In WSL, ensure WSLg is enabled
3. Verify the Gazebo backend is running: `ps aux | grep gzserver`

### Topic or message type mismatches between distros

**Problem**: Topics and messages don't match between ROS2 distros.

**Solution**:
1. Compare `ros2 interface show <msg_type>` on both systems
2. Check Gazebo plugin versions and update to match your distro combo

### Node doesn't appear in `ros2 node list`

**Problem**: Your node isn't showing up in the node list.

**Solution**:
1. Confirm the node actually started successfully
2. Check the terminal where you started it for any errors
3. Verify the node is still running and hasn't exited

### Useful Diagnostics

| Command | Purpose |
|---------|---------|
| `ros2 topic list` | See what topics are being published |
| `ros2 topic echo /name` | View message contents |
| `ros2 node info /node_name` | Inspect publishers/subscriptions |

### Still Stuck?

**Problem**: You're still having issues after trying the above solutions.

**Solution**:
- **AI is your friend** - ask it what changes have to be done to fix them
- If **major issues** are found: Capture terminal outputs, `ros2 topic list` and `ros2 node list`, and open an issue with those logs attached. We'll be happy to help you!
