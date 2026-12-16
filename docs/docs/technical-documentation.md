technical documentation

1. project architecture

The project uses Python and MuJoCo to develop and operate a simulated robotic pick-and-place system.

The simulation is based on the Franka Emika Panda robot model. The environment includes a working table, objects, target holes, lighting and cameras.

The existing simulation assets and configuration are provided by the project mentor.

2. simulation environment

MuJoCo is used to simulate the robot and its interaction with the environment.

The simulation contains:

- Franka Emika Panda robot arm
- Robotic gripper
- Working table
- Objects and target holes
- Camera system
- Lighting and visual elements

The scene is generated using the existing scene configuration and scene-building scripts.

3. robot model

The project uses the Franka Emika Panda robot.

The robot has seven arm joints and a gripper mechanism.

Important robot components include:

- Joints: Control the movement of the robot arm.
- Actuators: Apply control inputs to the robot.
- Gripper: Used to interact with objects.
- End-effector: The part of the robot used to perform tasks.

Robot joint positions and gripper information will be used during simulation and data collection.

4. software and libraries

Python is used to develop the project scripts.

MuJoCo provides the physics simulation environment.

NumPy is used for numerical calculations.

OpenCV is used for image processing and camera-related operations.

The project is developed using Visual Studio Code.

GitHub is used to manage source code and document development progress.

5. robot control and kinematics

Robot control will be developed using Python and MuJoCo.

Forward kinematics is used to calculate the end-effector position from the robot's joint positions.

Inverse kinematics is used to determine the required joint positions for a desired end-effector position.

These methods will support the development of the pick-and-place task.

6. camera system

The simulation includes cameras that can capture images of the working environment.

The captured images will be used to obtain visual information about objects.

The main properties of interest include:

- Object colour
- Object shape
- Object position
- Object size

7. data collection

The project aims to collect visual and robot movement data during simulation.

The collected information may include:

- Camera images
- Robot joint positions
- Gripper width
- Object positions
- Target positions
- Task status

The data will be organised and stored for further use.

8. development status

The simulation environment has been set up and successfully launched.

Further development will focus on understanding the existing code, implementing robot control, developing the pick-and-place task and building the data collection pipeline.

This document will be updated as the technical implementation progresses.
