# Snippets for Moveit-RViz visualization

## Aside: visualize MoveIt data on RViz

Quite easy: MoveIt implements a plugin called MotionPlanning you can easily add to the visualization. This plugin allows to do many funny things with the robot. 

- add the MotionPlanning visualization in RViz
- then set the correct fixed frame

## Import!

```cpp
#include <moveit_visual_tools/moveit_visual_tools.h>
#include <moveit_msgs/DisplayRobotState.h>
#include <moveit_msgs/DisplayTrajectory.h>
```

## Setup MoveIt visual in RViz

Code:

```cpp
namespace rvt = rviz_visual_tools; // as a Import in py!
// rvy::WHITE
// rvt::XLARGE

// the name is the base frame (specify your frame here)
moveit_visual_tools::MoveItVisualTools visual_tools("world");
visual_tools.deleteAllMarkers();
visual_tools.loadRemoteControl();
```

## User Prompt to RViz

The class `moveit_visual_tools::MoveItVisualTools` has a method `.prompt( "msg" )` useful to communicate with the user using text. 

```cpp
// moveit_visual_tools::MoveItVisualTools visual_tools
visual_tools.prompt( "this is a message prompted to RViz as window" )
```

The method is blocking: it waits for any input from the user. 

## Managing markers

Every time you want to create a visualization in RViz, the procedure is always the same:

1. (optional) delete all the previously defined markers, clean the visual
2. ... add everything you want
3. *trigger* the markers, i.e. send every marker to RViz displaying them
4. (optional) *prompt* the user

Notice that the *trigger* simply adds the new visuals to the scene, and nothing more. Previously defined markers are left unchanged. 

```cpp
// first, is it the case to remove previously set markers?
//    use this when passing from one visual to another one 
//    IT DELETES EVERY MARKER IN THE SCENE!
visual_tools.deleteAllMarkers();

// add your markers ...

// send the markers ("spawn")
visual_tools.trigger();

// optional: wait user input
visual_tools.prompt()
```

## Labeling axes

```cpp
// geometry_msgs::Pose target_pose;

visual_tools.publishAxisLabeled(target_pose, "labeled point");

// remember to trigger any update!
visual_tools.trigger( );
```

## Add a simple floating text

This text is visualized on the top of the RViz inner visual of the robot. 

```cpp
// namespace rvt = rviz_visual_tools;

// add a white xlarge text
//    position
Eigen::Isometry3d text_pose = Eigen::Isometry3d::Identity();
text_pose.translation().z() = 1.75;
// spawn the text
visual_tools.publishText(text_pose, "Motion Planning Pipeline Demo", rvt::WHITE, rvt::XLARGE);

// send the markers ("spawn")
visual_tools.trigger();
```

## Visualize a planned trajectory

Here the plan only is used. Perform this action after the planning. The method here works also with joint space planning. For cartesian paths, see below. 

```cpp
// moveit_visual_tools::MoveItVisualTools visual_tools;
/*
const moveit::core::JointModelGroup* joint_model_group =
      move_group_interface.getCurrentState()->getJointModelGroup(PLANNING_GROUP);
*/
// namespace rvt = rviz_visual_tools;
// geometry_msgs::Pose target_pose;
// move_group_interface.setPoseTarget(target_pose);
// moveit::planning_interface::MoveGroupInterface::Plan my_plan;
// move_group_interface.plan(my_plan);
/*
Eigen::Isometry3d text_pose = Eigen::Isometry3d::Identity();
text_pose.translation().z() = 1.75;
*/

// create a line starting from a pose and following the plan
visual_tools.publishAxisLabeled(target_pose, "pose1");
visual_tools.publishTrajectoryLine(my_plan.trajectory_, joint_model_group);

// publish the new markers
visual_tools.trigger();
```

### Visualizing cartesian paths

```cpp
// namespace rvt = rviz_visual_tools;
// moveit_visual_tools::MoveItVisualTools visual_tools;
// std::vector<geometry_msgs::Pose> waypoints;
// moveit_msgs::RobotTrajectory trajectory;

// visualize the path 
visual_tools.publishPath(waypoints, rvt::LIME_GREEN, rvt::SMALL);

// optional: label every waypoint
for (std::size_t i = 0; i < waypoints.size(); ++i)
    visual_tools.publishAxisLabeled(waypoints[i], "pt" + std::to_string(i), rvt::SMALL);
```

## 

# Useful links

- [moveIt C++ tutorial](https://ros-planning.github.io/moveit_tutorials/doc/move_group_interface/move_group_interface_tutorial.html#getting-started)
- [moveIt RViz source code from the code-tutorial](https://github.com/ros-planning/moveit_tutorials/blob/c149c30c04584f7a633d28d1faadf8e644c874ae/doc/move_group_interface/src/move_group_interface_tutorial.cpp#L81)
- [`moveit_visual_tools::MoveItVisualTools` class reference](http://docs.ros.org/en/jade/api/moveit_visual_tools/html/classmoveit__visual__tools_1_1MoveItVisualTools.html) in particular [the class constructor](http://docs.ros.org/en/jade/api/moveit_visual_tools/html/classmoveit__visual__tools_1_1MoveItVisualTools.html#a08c2221dcea04b98031ece5020f7b7fc)
- [`rvis_visual_tools::deleteAllMarkers()`](http://docs.ros.org/en/jade/api/rviz_visual_tools/html/classrviz__visual__tools_1_1RvizVisualTools.html#a93e7ee229b27f759bb2efd6e2e4fbffd)