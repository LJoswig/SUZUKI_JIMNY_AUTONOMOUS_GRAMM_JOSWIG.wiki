## 1. Overview

The Suzuki Jimny has been modified to support normal human, remote-controlled and autonomous driving. The system integrates a stereo camera, an autopilot controller, an NVIDIA Jetson computer, dedicated microcontroller boards and the vehicle's existing electronic and mechanical systems. The system architecture is divided into four functional layers: Sensor Input, High-Level Control, Low-Level Control and Actuation, as illustrated in the diagram below.

<img alt="System Architecture Overview" src="https://github.com/user-attachments/assets/56f8e447-7c5a-4664-b775-4af98a8b7d32" />

# Sensor Input

* ZED X Stereo Camera: Provides RGB images and depth information for road segmentation, centerline extraction and obstacle detection
* Herelink RC Unit: Enables remote-controlled vehicle commands and provides operator inputs to the CubePilot
* Here3 GNSS: Provides geographical positioning and velocity information for vehicle control, global localisation and future navigation applications



## 2. Jetson Software Architecture

## 3. Safety Layer

## 4. Related Documentation & Source Code