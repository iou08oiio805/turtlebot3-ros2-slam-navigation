# TurtleBot3 ROS2 SLAM Navigation

ROS2-based indoor autonomous navigation project using TurtleBot3 Burger, LiDAR SLAM, Navigation2, IR line following, and ultrasonic obstacle avoidance.

> Team project — 2025 IoT Autonomous Robot Competition  
> This repository is a curated portfolio snapshot. It currently includes a recovered SLAM map and project documentation. Original ROS2 workspace, firmware source, and demo media are being recovered separately.

## Project Goal

Build and validate an indoor autonomous robot system connecting:

1. TurtleBot3 hardware and sensor setup
2. ROS2-based robot communication
3. LiDAR-based SLAM map creation
4. Navigation2 goal-based autonomous driving
5. IR line following and ultrasonic obstacle avoidance

## System Overview

TurtleBot3 Burger  
- LDS-02 LiDAR → Cartographer SLAM → Occupancy Map  
- ROS2 Topics / TF / RViz → Localization and Navigation2  
- IR Sensors → Line-following control  
- Ultrasonic Sensor → Short-range obstacle detection  

## Recovered Artifact

| Artifact | Description |
|---|---|
| `maps/indoor_map.pgm` | Occupancy-grid map generated during indoor SLAM testing |
| `maps/indoor_map.yaml` | Portable navigation-map metadata |

The recovered map uses a 0.05 m resolution and retains the original origin used in navigation experiments.

## My Focus

- ROS2 environment setup and TurtleBot3 system operation
- LiDAR-based SLAM and RViz visualization
- Navigation-goal testing with generated maps
- Sensor and communication troubleshooting during integration
- Topic, network, storage-media, and sensor-connectivity diagnostics

## Key Lessons

- Static maps supported goal-based navigation around mapped walls and furniture.
- Dynamic obstacles, people, and objects outside the LiDAR sensing plane need additional perception and safety logic.
- ROS2 autonomy depends on stable sensing, networking, device configuration, and repeatable diagnostics as well as navigation algorithms.

## Repository Structure

- `assets/` — Demo photos, RViz captures, and videos to be added
- `docs/` — Architecture, setup notes, and troubleshooting records
- `firmware/` — Recovered OpenCR / Arduino source to be added
- `maps/` — Recovered SLAM map

## Current Scope

This repository does not redistribute TurtleBot3, ROS2, Cartographer, Navigation2, or ROBOTIS source code.

Original ROS2 workspace files, firmware, RViz settings, and demonstration media will be added only after their contents and provenance are reviewed.

## Next Update

- Add IR line-following firmware
- Add ultrasonic obstacle-avoidance firmware
- Add RViz screenshots or a short driving demonstration
- Document SLAM and Navigation2 execution workflow
- Add troubleshooting notes from the competition environment
