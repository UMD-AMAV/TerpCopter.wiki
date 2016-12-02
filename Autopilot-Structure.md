Vaporware ==> **Likely to change**

For developers: Use this as a programming reference. The goal is to allow closely related programs to be closely coupled, and unrelated programs to be highly decoupled. Ergo, this structure can be 'plug and play' for developers who wish to test different implementations of features.

For users: Just so that you know

## Autopilot
Decides which stage of the competition is the drone at.
Decides when to transition between states:
boot-up, takeoff, search, pursue (target found), package pickup & hold, package drop, return, emergency!
### Topics
Inputs:


Outputs:


## Comm
Inputs:


Outputs:


## Controller
**Performs tasks** like takeoff, hover, move left, yaw(?), land, obstacle avoidance, trajectory planning.
Contains PID/MBC/whathaveyou controller
Inputs:
Actual position/pose (6-states) and target position/pose (6-states)

Outputs:
Eg. roll, pitch, yaw rate, thrust


## Description
Contains models (drones, obstacles, environment, targets, packages)


## Driver
### Topics
Inputs:


Outputs:



## Gazebo
Nothing to see here for now.

## Sensor processor
Performs sensor fusion (SLAM,...) on inputs. Generates position/pose of drone and objects (targets, obstacles).
Contains drivers for different applicable raw sensors.
### Topics
Inputs:
Vision/lidar output (relative position/pose of objects in camera coordinates)
Raw IMU/optic flow data

Outputs:
Position of drone and objects in world coordinates

## Simulator
Inputs:


Outputs:


## Teleop
Inputs:


Outputs:


## Vision
Do not use forward facing camera for SLAM, there are too few reliable features in our environment.
Use forward facing camera/lidar for target and obstacle detection.
Contains drivers for different applicable raw sensors and servo controller.
Inputs:
Raw camera data (RGB)
Raw lidar data (depth & servo attitude)

Outputs:
Vision/lidar output (relative position/pose of objects in camera coordinates)
Servo controls (May be position, may just be on/off)
