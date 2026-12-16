project objectives

1. main objective

Develop a simulated robotic pick-and-place system using the Franka Emika Panda robot in MuJoCo.

The system should be able to interact with objects in a simulated environment, perform pick-and-place movements and collect relevant robot and camera data.

2. specific objectives

objective 1: simulation environment

Understand the existing MuJoCo environment.
Load and inspect the Franka Emika Panda robot model.
Understand the scene configuration, objects, target holes and cameras.
Verify that the simulation runs correctly.

objective 2: robot control

Understand the robot's joints and actuators.
Read and monitor robot joint positions.
Develop Python scripts for robot control.
Control the robot's end-effector position.

objective 3: kinematics

Study forward kinematics (FK).
Study inverse kinematics (IK).
Understand the relationship between joint positions and end-effector position.
Implement and test the required kinematics calculations.

objective 4: pick-and-place task

Identify the position of an object.
Move the robot towards the object.
Control the gripper to pick up the object.
Move the object towards its assigned target.
Release the object at the target position.
Evaluate whether the task is completed successfully.

objective 5: camera integration

Access the cameras in the simulation.
Capture images of the environment.
Obtain visual information about objects.
Work with object properties such as colour, shape, position and size.

objective 6: data collection

Record robot joint positions.
Record gripper information.
Capture corresponding camera images.
Synchronise image data with robot movement data.
Store the collected information in an organised format.

objective 7: dataset generation

Automate the data collection process.
Organise the collected data into a consistent dataset structure.
Check the quality and completeness of the collected data.
Work towards the dataset requirements specified by the project mentor.

objective 8: camera-based object selection

Use the robot camera system to observe objects in the simulated environment.
Identify objects based on visual properties such as colour and shape.
Distinguish the correct object from distractor objects.
Select the object that matches the target mould.
Ensure that distractor objects are ignored during the selection process.
Record the visual information used during object selection.

3. expected outcomes

A functioning MuJoCo simulation of the Panda robot.
A working robot control system.
A basic pick-and-place demonstration.
Camera image capture and processing.
A structured dataset containing relevant visual and robot movement information.

4. development status

All objectives are considered planned until they have been implemented and tested.

Progress and evidence of completion will be recorded in the project progress log.
