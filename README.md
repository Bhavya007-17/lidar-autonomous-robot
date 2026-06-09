# lidar-autonomous-robot

Maps unknown environments with SLAM and plans paths autonomously on ROS 2.

![ROS 2](https://img.shields.io/badge/ROS-2-22314E?logo=ros)
![Language](https://img.shields.io/badge/language-C%2B%2B-00599C?logo=cplusplus)
![Domain](https://img.shields.io/badge/domain-SLAM%20%2F%20LiDAR-blue)
![Status](https://img.shields.io/badge/status-in%20development-orange)

## Overview

`lidar-autonomous-robot` is a ROS 2 mobile robot that builds a map of an unknown space from LiDAR scans using SLAM, localizes within that map, and plans and follows collision-free paths to a goal autonomously. The goal is a robot that can be dropped into an unfamiliar environment and navigate it without a prior map.

> Early-stage project — this repository currently holds the structure, design docs, and roadmap. Implementation details are marked `TODO:` and filled in as the stack comes together.

## Features (planned)

- LiDAR-based SLAM for online mapping of unknown environments
- Localization within the generated map
- Autonomous path planning and obstacle avoidance
- ROS 2 Nav2-based navigation stack

## Tech stack

- **Framework:** ROS 2
- **Mapping/Localization:** SLAM (TODO: confirm package, e.g. `slam_toolbox`)
- **Navigation:** Nav2 (planned)
- **Sensor:** 2D/3D LiDAR (TODO: confirm model)
- **Language:** C++

## Architecture (intended)

1. **Sense** — stream LiDAR scans (and odometry) into ROS 2.
2. **Map** — run SLAM to build and update an occupancy map online.
3. **Localize** — track the robot's pose within the map.
4. **Plan & act** — Nav2 computes a global path and local trajectories to reach the goal while avoiding obstacles.

## Getting started

### Prerequisites

- TODO: ROS 2 distro (e.g. Humble / Jazzy)
- TODO: SLAM + Nav2 packages, LiDAR driver
- `colcon` build tools

### Build

```bash
colcon build
source install/setup.bash
```

### Run

TODO: add bringup/launch instructions once nodes are implemented.

## Repository layout

```
src/     # ROS 2 packages / source code
docs/    # design notes, diagrams, documentation
```

## Status

In development — scaffolding and design phase.

## Roadmap

- TODO: select LiDAR hardware and ROS 2 distro
- TODO: bring up LiDAR driver + odometry
- TODO: integrate SLAM mapping
- TODO: integrate Nav2 path planning
- TODO: real-world testing + demo video

## License

MIT — see the [LICENSE](LICENSE) file.

## Contact

Bhavya Dosi — [LinkedIn](https://www.linkedin.com/in/bhavya-dosi)
