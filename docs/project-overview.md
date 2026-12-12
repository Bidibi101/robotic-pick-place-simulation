# project overview

## 1. introduction

This project focuses on developing a robotic pick-and-place simulation using the Franka Emika Panda robot and MuJoCo.

The main idea is to simulate a robot arm that can identify objects, pick them up and place them into their corresponding target positions.

The project uses a simulated environment containing a robot arm, objects, a table, target holes and cameras. The existing simulation environment and robot model are provided by the project mentor.

## 2. project goals

The main goals of this project are:

- Understand and work with the existing MuJoCo simulation environment.
- Control the Panda robot using Python.
- Explore forward kinematics and inverse kinematics.
- Develop a basic pick-and-place task.
- Integrate camera data into the simulation.
- Collect robot movement data and camera images.
- Organise the collected data into a usable dataset.

## 3. tools and technologies

- Python: Main programming language.
- MuJoCo: Physics simulation environment.
- OpenCV: Image processing and camera data handling.
- NumPy: Numerical calculations.
- VS Code: Development environment.
- GitHub: Source code management and project documentation.

## 4. project workflow

The planned workflow consists of the following stages:

1. Set up and inspect the existing simulation environment.
2. Understand the Panda robot model and its components.
3. Develop robot joint control.
4. Implement forward and inverse kinematics.
5. Develop a pick-and-place demonstration.
6. Integrate camera image capture.
7. Collect and organise robot and camera data.
8. Generate and evaluate the dataset.

## 5. current status

The initial development environment has been set up. MuJoCo and Python are installed, and the provided simulation scene has been successfully launched.

The project is currently moving towards understanding the existing robot model and developing basic robot control.

## 6. documentation

Further technical details, development progress, objectives and encountered problems are recorded in the other documents inside the `docs` folder.
