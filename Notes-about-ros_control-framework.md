# ROS control Framework

Some general notes about the ros_control framework. 

# ⁉️ Why should I use *ros_control*?

- it exposes standard ROS interfaces allowing other 3rd-party frameworks (MoveIt, NavStack, …) to drive the robot in a reasonably simple way
- *no need of additional implementations for any controller of the robot*
- a standard way to drive and control a robot in ROS framework
- support for the most common types of controllers

## 📚 Components of *ros_control*

- Hardware Abstraction Layer — emulate/use real hardware, communicate with the robot using a communication BUS
- Controller manager — manage the set of the controllers; start, stop, and configure controllers
- transmission interface — specified in the URDF files

## ❓ What is Hardware Abstraction Layer?

It is the core of ros_control, which serves as a bridge to different simulated and real robots, based on the roscpp class **`[hardware_interface::RobotHW](http://docs.ros.org/en/jade/api/hardware_interface/html/c++/classhardware__interface_1_1RobotHW.html)`**, the father class for any robot-specific controller implementation. 

In simple terms, this software is able both

- to communicate with hardware on a real robot
- and to simulate a real hardware implementation, with automatic integration with Gazebo and RViz

The framework is implemented in real time, because of the nature of the problem. 

## 📚 How it works — high level

## IO model

Inputs:

- LOOP INPUT : the joint state, from encoders or something emulating them
- TARGET INPUT : the point to reach

Generation of the control signal:

- ros_control implements a loop control system for the joints, typically based on effort control
- usually it is a PID controller

## System Structure — the ros_control pipeline

In a nutshell, the framework controls each joint with a simple pipeline:

- *MOTOR* — a joint is actuated by a motor, applying a force to make it move
    
    in URDF we can define a “fake” motorusing the gazebo_ros_control plugin
    
- *HARDWARE INTERFACE* — in order to control the motor, each motor has a hardware interface which takes a input and turns it into a effort command.
    
    📎 see in particular → [http://docs.ros.org/en/jade/api/hardware_interface/html/c++/joint__command__interface_8h_source.html](http://docs.ros.org/en/jade/api/hardware_interface/html/c++/joint__command__interface_8h_source.html)
    
    The simplest one is the effort joint interface which simply takes a force as input and converts it into a format understandable by the motor. 
    
    There are also a position interface and a velocity interface, with vlear meaning of terms.
    
- *LOW-LEVEL CONTROLLER* — the controller is a block in a closed-loop system (see control theory, since we’re talking especially about low-level control). The overall loop generates a output compatible with the given hardware interface, taking as inputs the feedback of the system as well as the objective to reach.
    
    Usually a PID controller is employed; their parameters are specified in the `motors_config.yaml` file. 
    
- *ROS CONTROL NODE INTERFACE* — the ROS framework also provides some nodes making simpler to communicate with the low level infrastructure.

## 📚 Naming conventions

let’s assume to control the joint `???`. 

In the URDF/.gazebo file:

- transmission name: `???_trans`
- motor name: `???_motor`

in config file:

- file name: `???(your namespace)_config` or also `motors_config` is good
- controller name: `???_controller`

# ⚙️ how to Install the ros_control framework

For ROS1 Noetic, use this:

```bash
sudo apt-get install -y ros-noetic-ros-control ros-noetic-ros-controllers ros-noetic-gazebo-ros-pkgs ros-noetic-gazebo-ros-control

```

# ⚙️ How to apply ros_control to your URDF model

👆 we’re strictly referring to a *emulated* environment here using both Gazebo and RViz. 

📎 very interesting is this page → [https://classic.gazebosim.org/tutorials?tut=ros_control](https://classic.gazebosim.org/tutorials?tut=ros_control)

👆 Just a bit of notation for templating. Remember to replace `???` in the code with your custom names. In particular, `???(field)` requires to replace the symbol `???` with something already defined in the previous steps. See the example:

```xml
<!-- insert here the name -->
<field>???</field>

<!-- remember to use here the same name! -->
???(field)
```

## 1 — Define the Gazebo ros control plugin

it is needed in order to emulate the control through Gazebo simulation environment. Add this to your .gazebo file:

```xml
<gazebo>
	<plugin name="gazebo_ros_control" filename="libgazebo_ros_control.so">
		<robotNamespace>/???</robotNamespace>
	</plugin>
</gazebo>
```

⚠️ Please take into account that your `robotNamespace` corresponds to the prefix of the config file, as well as the first tag of the yaml file specifying the PID controllers. 

## 2 — Specify transmission characteristics - Motors

once defined the joint to control, you have to define its motor as a simple XML tag, as showed here below, already configured in the most typical way (remember to replace the `???` symbol with your names):

```xml
	<transmission name="???_trans">
	<type>transmission_interface/SimpleTransmission</type>
	<joint name="???">
		<hardwareInterface>hardware_interface/EffortJointInterface</hardwareInterface>
	</joint>
	<actuator name="???">
		<hardwareInterface>hardware_interface/EffortJointInterface</hardwareInterface>
		<mechanicalInterface>1</mechanicalInterface>
	</actuator>
</transmission>
```

### Available Types of Transmission

- `transmission_interface/SimpleTransmission` is the default transmission, always defined
    
    Notice that `transmission_interface/SimpleTransmission` corresponds to the class `transmission_interface::SimpleTransmission`.
    
- you can of course implement every other controller. See the links on the bottom of this page to find some already-available transmission types.

### Available Hardware interfaces

📎 In particular, see → [http://wiki.ros.org/ros_control#Hardware_Interfaces](http://wiki.ros.org/ros_control#Hardware_Interfaces)

- `hardware_interface/EffortJointInterface` —  a control based on forces (the most typical control type)
- `hardware_interface/VelocityJointInterface` — velocity-based control
- `hardware_interface/PositionJointInterface` — it takes into account the target position only

## 3 — Define the control parameters

Setting up the PID controllers is simple. Just add a .yaml file named `???_control.yaml` in your config folder. **Notice that `???` is your namespace** specified in configuring the Gazebo plugin. The syntax is pretty much similar to the following one. 

```yaml
???(your_namespace):
	# --------------------------
	joint_state_controller:
		type: joint_state_controller/JointStateController
		publish_rate: 50
	
	# --------------------------
	# for each motor you defined ...
	???_controller:
		type: effort_controllers/JointPositionController
		joint: ???(name of the actuated joint)
		pid: {p: ???, i:???, d:???}
```

## 4 — Launch the ROS interface

here’s a general template for launching the high-level abstraction of the controllers. 

👆 Start this launch only after loaded the model in Gazebo.

```xml
<?xml version="1.0"?>
<launch>

<!-- list of all the motors inside the model -->
<arg name="motors" default="???(... all the names of the controllers)" />
<arg name="out" default="screen" />

<!-- load the parameters of the controllers in the param server -->
<rosparam file="$(find ???)/config/???.yaml" command="load"/>

<!-- load the controllers --> 
<node name="controller_spawner" pkg="controller_manager" type="spawner" 
	respawn="false" output="$(arg out)" ns="/???(your namespace)" 
	args="$(arg motors)"/>

</launch>
```

# 📎 Useful Links

- official page of ros_control → [[ROS wiki - ros_control](http://wiki.ros.org/ros_control)](http://wiki.ros.org/ros_control)
    - *in particular, see the Diagram of the system → [[ros_control main diagram](http://wiki.ros.org/ros_control?action=AttachFile&do=get&target=gazebo_ros_control.png)](http://wiki.ros.org/ros_control?action=AttachFile&do=get&target=gazebo_ros_control.png)*
    - here’s an additional resource about the framework as github wiki → [[ros_control gitHub wiki](https://github.com/ros-controls/ros_control/wiki)](https://github.com/ros-controls/ros_control/wiki)
    - here’s the list of all the components under ros_control → [[list of nodes](http://wiki.ros.org/ros_control#Controllers)](http://wiki.ros.org/ros_control#Controllers)
    - about the URDF interfaces → [[Transmission URDF interfaces](http://wiki.ros.org/ros_control#Transmission_URDF_Format)](http://wiki.ros.org/ros_control#Transmission_URDF_Format)
- for further information about the ROS control framework, give a look at this paper → [[ros_control: a generic and simple control framewrk for ROS (full paper PDF)](http://www.theoj.org/joss-papers/joss.00456/10.21105.joss.00456.pdf)](http://www.theoj.org/joss-papers/joss.00456/10.21105.joss.00456.pdf)
    - just for fun, see also this list of papers on the IIT site → [[robotic-software](https://www.iit.it/it-IT/web/dynamic-legged-systems/robotic-software)](https://www.iit.it/it-IT/web/dynamic-legged-systems/robotic-software)
    - it is mentioned here as well → [[ros_controllers ROS wiki](http://wiki.ros.org/ros_controllers)](http://wiki.ros.org/ros_controllers)
- GitHub repo for ROS controlers → [[ros-control/ros_controllers on GitHub](https://github.com/ros-controls/ros_controllers/tree/melodic-devel)](https://github.com/ros-controls/ros_controllers/tree/melodic-devel)
    
    the repo is interesting even for the fact that it contains many examples helpfur for understanding how to implement your own controllers  for your project. 
    
    In particular, give a look at
    
    - [[effort_controllers](https://github.com/ros-controls/ros_controllers/tree/melodic-devel/effort_controllers/include/effort_controllers)](https://github.com/ros-controls/ros_controllers/tree/melodic-devel/effort_controllers/include/effort_controllers)
    - [[position_controllers](https://github.com/ros-controls/ros_controllers/tree/melodic-devel/position_controllers/include/position_controllers)](https://github.com/ros-controls/ros_controllers/tree/melodic-devel/position_controllers/include/position_controllers)
    - [[velocity_controllers](https://github.com/ros-controls/ros_controllers/tree/melodic-devel/velocity_controllers/include/velocity_controllers)](https://github.com/ros-controls/ros_controllers/tree/melodic-devel/velocity_controllers/include/velocity_controllers)
    - [[joint_trajectory_controllers](https://github.com/ros-controls/ros_controllers/tree/melodic-devel/joint_trajectory_controller)](https://github.com/ros-controls/ros_controllers/tree/melodic-devel/joint_trajectory_controller)
    - [[joint_state_controllers](https://github.com/ros-controls/ros_controllers/tree/melodic-devel/joint_state_controller/include/joint_state_controller)](https://github.com/ros-controls/ros_controllers/tree/melodic-devel/joint_state_controller/include/joint_state_controller)
- MoveIt official page, for path planning and manipulation → [[MoveIt](https://moveit.ros.org/)](https://moveit.ros.org)
- ROS NavStack, official documentation online, for autonomous navigation → [[ROS navigation Stack](http://wiki.ros.org/navigation)](http://wiki.ros.org/navigation)
- about `hardware_interface::RobotHW` roscpp class → [http://docs.ros.org/en/jade/api/hardware_interface/html/c++/classhardware__interface_1_1RobotHW.html](http://docs.ros.org/en/jade/api/hardware_interface/html/c++/classhardware__interface_1_1RobotHW.html)
- index of the messages for ros_control, the package containing them is → [[control_msgs](http://wiki.ros.org/control_msgs)](http://wiki.ros.org/control_msgs)
- about the package → [[joint_trajectory_controller](http://wiki.ros.org/joint_trajectory_controller?distro=noetic)](http://wiki.ros.org/joint_trajectory_controller?distro=noetic)
- ROS WIKI page about the transmission interface, a simple index of resources available online → [[transmission interface](http://wiki.ros.org/transmission_interface)](http://wiki.ros.org/transmission_interface)
- an example about how to set a URDF model with Gazebo controllers → [https://github.com/ros-simulation/gazebo_ros_demos/tree/kinetic-devel/rrbot_control](https://github.com/ros-simulation/gazebo_ros_demos/tree/kinetic-devel/rrbot_control)
    - you can find here some other demos → [https://github.com/ros-simulation/gazebo_ros_demos](https://github.com/ros-simulation/gazebo_ros_demos)
    - official Gazebo page → [https://gazebosim.org/home](https://gazebosim.org/home)