## 1. Overview

The Suzuki Jimny has been modified to support normal human, remote-controlled and autonomous driving. The system integrates a stereo camera, an autopilot controller, an NVIDIA Jetson computer, dedicated microcontroller boards and the vehicle's existing electronic and mechanical systems. The system architecture is divided into four functional layers: Sensor Input, High-Level Control, Low-Level Control and Actuation, as illustrated in the diagram below.

<img alt="System Architecture Overview" src="https://github.com/user-attachments/assets/56f8e447-7c5a-4664-b775-4af98a8b7d32" />

### Sensor Input

The system receives three main inputs: environmental data, remote-control commands and GNSS data. The ZED X stereo camera captures RGB images and depth information of the vehicle's surroundings for autonomous road following and obstacle detection. The HereLink RC system enables remote vehicle operation by wirelessly transmitting steering, velocity and braking commands from the handheld Remote Unit to the vehicle-mounted Air Unit via their respective antennas. The Here3 GNSS module provides geographical position and velocity data.

Both RC and GNSS data are received by the CubePilot (Cube Orange+) and forwarded to the NVIDIA Jetson for further processing.



* ZED X Stereo Camera: Provides RGB images and depth information of the vehicle's surroundings for road segmentation, centerline extraction and obstacle detection
* Remote Control: The RC system allows an operator to control the vehicle remotely using the HereLink controller. RC inputs are received by the CubePilot autopilot controller, which forwards relevant control information to the Jetson. 
* GPS: The Here3 GNSS module provides geographical positioning and velocity data to the CubePilot.

### High-Level Control

The CubePilot (Cube Orange+) receives RC and GNSS data and forwards relevant information to the Jetson. The NVIDIA Jetson Orin NX is the main computer. It runs Ubuntu 22.04 and ROS 2 Humble and processes camera and driving-related data. It is responsible for:

* Road segmentation and centerline extraction
* Autonomous road following
* Generating steering angle commands
* Generating velocity and braking commands
* Detecting obstacles and triggering autonomous safety stops
* Monitoring safety conditions

The Jetson communicates with the low-level controllers via two USB serial connections:
| Interface | Connected Board | Transmitted Commands |
| --- | --- | --- |
| USB0 | Steering Board | Steering commands |
| USB1 | SteerfBoard | Velocity and braking commands |

_USB0 and USB1 represent the connections illustrated in the architecture diagram. The actual Linux device names may change when USB devices are reconnected._

### Hardware


## 2. Jetson Software Architecture

## 3. Safety Layer

## 4. Related Documentation & Source Code