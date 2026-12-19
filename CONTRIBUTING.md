# Contributing to inmoov_i2_urdf

The [Lucy Robotics contributing guide](https://github.com/Lucy-Robotics/.github/blob/master/CONTRIBUTING.md) covers work packages (OpenProject), branches, commits, pull requests and reviews. This page adds what is specific to this package.

## Setup

You need ROS 2 Jazzy. Check the package out as `src/inmoov_i2_urdf` in [lucy_ws](https://github.com/Lucy-Robotics/lucy_ws), next to `lucy_ros_packages`.

See the [developer guide](docs/DEVELOPER.md) for the layout and how to edit the model.

## Checks

Run what CI runs before you push, from the workspace root with ROS sourced:

```sh
colcon build --symlink-install --packages-up-to inmoov_i2_urdf lucy_config_generator --cmake-args -DBUILD_TESTING=ON
source install/setup.bash
colcon test --packages-select inmoov_i2_urdf --event-handlers console_direct+
colcon test-result --verbose
```

`.lucy/checks.json` lists the quick checks that run from the package folder: `actionlint` and `pytest`. They do not replace `colcon test`, which also runs the ament linters.

## Meshes

A pull request that changes a mesh also updates its GLB copy. The `GLB meshes` workflow commits it on branches of this repository and fails on forks when it is stale.

## Robot safety

Test with `mode:=mock` or `mode:=sim`. A change that can move the robot (joint limits, hardware YAML, controllers) says so in its pull request.

## License

Any contribution that you make to this repository will
be under the GNU General Public License, as dictated by that
[license](https://opensource.org/licenses/GPL-3.0).

See the [Code of Conduct](CODE_OF_CONDUCT.md).
