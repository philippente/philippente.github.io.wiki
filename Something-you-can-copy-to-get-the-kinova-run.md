1. Make sure that your summer school package summer_school_2017_robotics or summer_school_2017_kinova_solution is in the /src directory
  * If you don't have it, then you can get the package from
    `cd ~/catkin/src && git clone https://git.zlw-ima.rwth-aachen.de/hz658832/summer_school_2017_kinova_solution.git`
  * If you do have the summer_school_2017_robotics but you did not get the solution, the it is recommended for you that you copy the solution package in another directory, such as Desktop by doing so
   ` cd ~/Schreibtisch && git clone https://git.zlw-ima.rwth-aachen.de/hz658832/summer_school_2017_kinova_solution.git`
   Please notice that in one ROS Workspace, we can have only one kind of Package, which should not only have a unique name but also setup in the CMakefile and package.xml.

2. Then you need to install the MoveIt Pacakge using:
   ` sudo apt install ros-indigo-moveit-full`
   If you see [J/n] (because it is german language), you just type Enter and keep it moving on.

3. Once you finished that, go back to the top directory of /src, and type 
    `catkin_make`
   to build your ros packages.

4. If you got no errors, then you can start playing with your robot's demostration
   Notice that If you want to see your Robot with RVIZ launch, you need to translate it from *.xacro to *.urdf by doing so:
    `roscd kinova_description/urdf`
    `rosrun xacro xacro.py j2n6s300_full_left.xacro > tmp_left.urdf`
   The same for the robot on the right:
   ` rosrun xacro xacro.py j2n6s300_full_right.xacro > tmp_right.urdf`
   And now you can display it using RVIZ
  * If you want to see your Robot Model only (without its environment), type:
   ` roslaunch kinova_description display_kinova_robot_original.launch `
  * If you want to see the Robot with its environment, type:
    `roslaunch kinova_description display_kinova_robot_robot.launch model_name:="tmp_left"`
    or
    `roslaunch kinova_description display_kinova_robot_robot.launch model_name:="tmp_right"`
   
That' it!


  
