# PB Hover
### Vision-Based Autonomous Hovercraft Simulation

PB Hover is a robotics training project developed within the **Aerial Robotics Group (NRA)** of **SEMEAR – University of São Paulo (USP), São Carlos, Brazil**.

The project focuses on implementing vision-based autonomous navigation for a hovercraft in a simulated environment, integrating robotic simulation, image processing, and motion control.

The system uses **ROS Noetic, Gazebo, Python, and OpenCV** to detect a visual target and autonomously navigate toward it.

## Project Overview

The objective is to enable the simulated hovercraft to identify a red object using an onboard camera and move toward it autonomously.

Based on the object's position and apparent area in the camera image, the system:

- Detects the target through color segmentation.
- Estimates its position and horizontal displacement from the image center.
- Aligns the hovercraft with the target.
- Moves forward while continuously correcting its trajectory.
- Stops when the target reaches a predefined proximity threshold.
- Searches for the target again if it is temporarily lost.

This project was developed as part of the NRA training activities and represents an initial implementation of autonomous perception and control in a simulated robotic platform.

## System Architecture

The software is organized around two main ROS nodes:

| Node | Description |
|---|---|
| `visao_node.py` | Processes camera images using OpenCV, segments the red target, and estimates its center, area, and horizontal error. |
| `control_node.py` | Receives the visual information and generates velocity commands to control the hovercraft through the `/cmd_vel` topic. |

### Perception and Control Pipeline

```text
Camera Image
     |
     v
Red Object Detection
     |
     v
Target Position and Area Estimation
     |
     v
Horizontal Alignment
     |
     v
Forward Movement
     |
     v
Trajectory Correction
     |
     v
Target Proximity Check
     |
     v
Stop
```

If the target is not detected, the controller enters a search behavior, rotating the hovercraft to locate it again.

## State Machine

The navigation logic is organized into four conceptual states:

```mermaid
flowchart TD
    A["SEARCHING<br/>Rotates to locate the target"] 
    B["ALIGNING<br/>Reduces horizontal image error"]
    C["TRACKING<br/>Moves toward the target"]
    D["STOPPED<br/>Stops when the target is close enough"]

    A -->|"Target detected"| B
    B -->|"Error within tolerance"| C
    C -->|"Large alignment error"| B
    C -->|"Target area reaches threshold"| D
    D -->|"Target lost"| A
```

### State Descriptions

- **Searching:** The hovercraft rotates to locate the red target when it is not visible.
- **Aligning:** The controller adjusts the hovercraft's orientation to bring the target closer to the center of the camera image.
- **Tracking:** The hovercraft moves forward while monitoring the target position and correcting its trajectory when necessary.
- **Stopped:** Forward movement is interrupted when the target reaches the predefined proximity threshold.

The controller can return to the searching state if the target is lost, or to the aligning state if the horizontal error becomes too large during movement.

## Technologies

- **ROS Noetic** — communication between nodes and robot control.
- **Gazebo** — simulated robotic environment.
- **Python** — implementation of perception and control nodes.
- **OpenCV** — image processing and color-based target segmentation.
- **Docker** — development environment and ROS execution.

## Repository Structure

```text
pb_hover/
├── launch/
│   ├── gazebo.launch
│   └── hover.launch
├── src/
│   ├── visao_node.py
│   └── control_node.py
├── urdf/
│   └── hover.xacro
├── worlds/
│   └── mundo.world
├── models/
├── CMakeLists.txt
└── package.xml
```

## Running the Simulation

### Prerequisites

The project requires a configured ROS Noetic environment with Gazebo and the package dependencies installed.

The ROS workspace must also be built before launching the simulation.

### Launch

Source the ROS installation and workspace:

```bash
source /opt/ros/noetic/setup.bash
source ~/catkin_ws/devel/setup.bash
```

Launch the simulation:

```bash
roslaunch pb_hover hover.launch
```

The launch file starts the Gazebo environment and the ROS nodes responsible for visual perception and autonomous control.

## Project Scope

PB Hover focuses on the integration of visual perception and autonomous movement in a simulated hovercraft.

The implementation provides a foundation for understanding and developing:

- Camera-based object detection.
- Image-coordinate error estimation.
- ROS node communication.
- State-machine-based navigation.
- Autonomous target tracking in simulation.

The system is designed for simulation and does not represent a complete aerodynamic or physical model of a real hovercraft.

## Context

Developed as a practical training assignment within the **Núcleo de Robótica Aérea (NRA)** of **SEMEAR – USP São Carlos**.
