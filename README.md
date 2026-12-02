# 2D SLAM with RPLIDAR A1 + Hector SLAM (ROS Noetic)

Real-time 2D mapping with a **RPLIDAR A1** laser scanner and **Hector SLAM** — **without wheel odometry**.
The LiDAR is moved by hand (handheld mapping), and the map is built purely from laser scan matching.
The whole system (driver + TF + SLAM + RViz) starts with **one launch file**.

<img width="750" src="https://github.com/user-attachments/assets/5ec3051a-c9ab-465d-8567-db418f954d76" />

*2D map of a 30 m corridor, built with handheld RPLIDAR A1 — no odometry.*

**Video:** 

https://github.com/user-attachments/assets/46e2dc98-79e8-42c5-923e-9e6768f43c3b


## How Hector SLAM works (and how it differs from other SLAM algorithms)

Hector SLAM builds a map using **scan matching**: each new laser scan is aligned with the existing
map by optimizing the scan-to-map fit (Gauss–Newton on a multi-resolution grid map). The robot's
motion is estimated **from the scans themselves**, so no wheel encoders or odometry are required.

| Algorithm | Core idea | Odometry needed? | Loop closure |
| --- | --- | --- | --- |
| **Hector SLAM** | Scan matching on multi-resolution grid maps | **No** — LiDAR only | No |
| **Gmapping** | Rao-Blackwellized particle filter (scan + odometry) | Yes | Indirect (via particles) |
| **Cartographer** | Scan matching + pose graph optimization | Usually (LiDAR + IMU/odom) | Yes |

**Consequences (important in practice):**

- ✅ Works with nothing but a LiDAR — ideal for handheld mapping and quick tests.
- ✅ High update rate and accurate local maps at 5 cm resolution.
- ⚠️ **No loop closure** — drift accumulates over long distances; the map does not correct itself
when you return to the starting point.
- ⚠️ Scan matching needs geometric features: long empty corridors or fast rotation can break it.

## System architecture

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/b687b700-8c5c-4db7-9e4f-ff6179e6f63b" />

| Component | Role |
| --- | --- |
| RPLIDAR A1 | 360° LiDAR, connected via USB (`/dev/ttyUSB0`) |
| `rplidar_ros` | Driver, publishes scans to `/scan` (frame `laser`) |
| `hector_mapping` | SLAM node: scan matching, publishes `/map` and the pose |
| `static_transform_publisher` | Static TF `map → laser` |
| RViz | Live map and scan visualization |
| `map_server` | Saves the finished map to `.pgm` + `.yaml` |

## Repository structure

```javascript
hector_slam/
├── my_slam/
│   ├── CMakeLists.txt
│   ├── package.xml
│   └── launch/
│       ├── hector.launch   # driver + TF + SLAM + RViz in one file
│       └── hector.rviz     # RViz config (save it once, see below)
├   
└
```

my_slam/                 
            ├── package.xml           
            ├── CMakeLists.txt        
            └── launch/
                └── hector.launch

## Requirements

- Ubuntu 20.04 + [ROS Noetic](http://wiki.ros.org/noetic/Installation/Ubuntu)
- Packages:

```bash
sudo apt install ros-noetic-hector-slam ros-noetic-map-server ros-noetic-tf
```

- RPLIDAR driver (built from source):

```bash
cd ~/catkin_ws/src
git clone https://github.com/Slamtec/rplidar_ros.git
```

## Installation

```bash
cd ~/catkin_ws/src
git clone https://github.com/hassanjizzine0-afk/hector_slam.git
cd ~/catkin_ws
catkin_make
source devel/setup.bash
```

## Usage

### 1. Connect the LiDAR and allow access to the port

```bash
sudo chmod 666 /dev/ttyUSB0
```

### 2. Start everything with one launch file

```bash
roslaunch my_slam hector.launch
```

This single command replaces five separate terminals: it starts the RPLIDAR driver,
the static TF `map → laser`, the `hector_mapping` node, and RViz.

### 3. Move the LiDAR slowly and watch the map grow in RViz

If RViz opens empty: set **Fixed Frame = `map`**, then add displays for the **`/map`** (Map)
and **`/scan`** (LaserScan) topics.

> Save this RViz setup once via *File → Save Config As* → `my_slam/launch/hector.rviz`,
> so it loads automatically next time.

### 4. Save the map

```bash
rosrun map_server map_saver -f my_map
```

## SLAM parameters used (hector.launch)

| Parameter | Value | Why |
| --- | --- | --- |
| `base_frame`, `odom_frame` | `laser` | No robot base or odometry — the LiDAR is the reference |
| `map_resolution` | `0.05` | 5 cm per cell — good detail vs. CPU load |
| `map_size` | `2048` | 2048 × 0.05 m ≈ 102 × 102 m map area |
| `map_update_distance_thresh` | `0.05` | Map updates after 5 cm of motion (default 0.4 m is too coarse for handheld) |
| `map_update_angle_thresh` | `0.05` | Map updates after ~3° of rotation |
| `laser_min_dist` / `laser_max_dist` | `0.15` / `5.0` | Filters unreliable points; RPLIDAR A1 reliable range is a few meters |
| `map_pub_period` | `0.2` | Map republished 5× per second for smooth display |

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `cannot open /dev/ttyUSB0` | `sudo chmod 666 /dev/ttyUSB0`, check the USB cable (power-only cables won't work) |
| Map does not update | Lower `map_update_distance_thresh` / `map_update_angle_thresh`; move the LiDAR slower |
| Map is skewed / doubles walls | Rotate slower; add more features to the scene; avoid long featureless corridors |
| `Fixed frame [map] does not exist` | Check that the static TF publisher is running (it is included in the launch file) |

## Roadmap

- [ ] Add an IMU (MPU6050) for stabilization during fast motion and tilt
- [ ] Compare the resulting map with Gmapping and Cartographer on the same data
- [ ] Mount the LiDAR on a mobile robot and fuse wheel odometry
- [ ] Evaluate loop closure options for large-area mapping

## Credits

- SLAM algorithm: [tu-darmstadt-ros-pkg/hector_slam](https://github.com/tu-darmstadt-ros-pkg/hector_slam) (used via `ros-noetic-hector-slam`)
- LiDAR driver: [Slamtec/rplidar_ros](https://github.com/Slamtec/rplidar_ros)
- This repository contains my integration and configuration: the unified launch file,
tuned parameters for handheld mapping, and documentation.

