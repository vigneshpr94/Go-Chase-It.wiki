Welcome to the Go-Chase-It wiki!

Summarizing this Project:
* Created a **my_robot** ROS package to hold the robot, the white ball, and the world.
* Designed a differential drive robot with the Unified Robot Description Format. Added two sensors to your robot: a lidar and a camera. Added Gazebo plugins for the robot’s differential drive, lidar, and camera.
* The **world.launch** file launches your world with the white-colored ball and your robot.
* Created a **ball_chaser** ROS package to hold the C++ nodes.
* Wrote a _**drive_bot**_ C++ node that will provide a `ball_chaser/command_robot` service to drive the robot by controlling its linear x and angular z velocities. The service should publish to the wheel joints and return back the requested velocities.
* Wrote a _**process_image**_ C++ node that reads the robot’s camera image, analyzes it to determine the presence and position of a white ball. If a white ball exists in the image, the node requests a service via a client to drive the robot towards it.
* The **ball_chaser.launch** runs both the _**drive_bot**_ and the _**process_image**_ nodes.