# inmoov_i2_urdf

ROS 2 Jazzy robot package for the InMoov i2: URDF/xacro, meshes, ros2_control and Gazebo descriptions, hardware YAML and launch files. It is checked out as `src/inmoov_i2_urdf` in [lucy_ws](https://github.com/Lucy-Robotics/lucy_ws).

Team rules (branches, commits, PRs, reviews) come from the `lucy-guidelines` plugin enabled in `.claude/settings.json`.

## Commands

From the workspace root, with ROS sourced and `lucy_ros_packages` in `src`:

```sh
colcon build --symlink-install --packages-up-to inmoov_i2_urdf lucy_config_generator --cmake-args -DBUILD_TESTING=ON
source install/setup.bash
colcon test --packages-select inmoov_i2_urdf --event-handlers console_direct+
colcon test-result --verbose
ros2 launch lucy_bringup lucy.launch.py robot_package:=inmoov_i2_urdf mode:=mock
```

`.lucy/checks.json` lists the quick checks to run from this folder before a push. Tests that need xacro are skipped when it is not installed.

## Layout

- `description/urdf/inmoov.urdf.xacro`: only xacro entry point
- `description/robot_description`: links, joints, meshes, `model_scale`
- `description/ros2_control`, `description/gazebo`: hardware and simulation blocks
- `config`: controllers, launch defaults, RViz, hardware YAML
- `launch`: control, Gazebo, RViz and joint preview
- `plugins`: mock sensor plugin for Gazebo
- `test`: pytest suite, run by `colcon test` with the ament linters
- `archive`: lineage assets, not installed
- `docs`: developer, hardware mapping and model notes

## Generated files

`inmoov_ros2_control.xacro`, `controllers.yaml`, `gazebo.xacro` and `gazebo_bridge.yaml` come from `lucy_config_generator` (in `lucy_ros_packages`). Do not edit them by hand.

## Always

- Never move, torque-enable or take control of a real robot. Use `mode:=mock` or `mode:=sim`; never `mode:=real`.
- `control.launch.py` drives real hardware unless given `use_mock_hardware:=true`.
- The package name, `launch/control.launch.py`, `config/control.launch.yaml`, joint names, topics and hardware YAML keys are used by other repositories. Search their users there before changing one.
