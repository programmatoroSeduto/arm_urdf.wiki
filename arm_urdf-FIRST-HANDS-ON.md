⚠️ NOT WORKING -- there's something missing here. ⚠️ 

# MoveIt -- Setup Assistant

```bash
roslaunch moveit_setup_assistant setup_assistant.launch
```

The setup assistant allows two things: 

- modify a existing MoveIt package
- *create a new MoveIt package* containing the URDF model customized for the MoveIt framework

Notice that *MoveIt doesn't support XACRO*. 

## Steps -- create a new MoveIt package

This is a simple example to understad how setup assistant works. In particular, in this example,

- I used the XACRO model within this repository (include `urdf/main.xacro`)
- no collision checking
- no virtual joints
- only one pose, the starting one
- no specification for the end effector
- no passive joints
- no 3D perception sensors

1. open up the `moveit_setup_assistant`
    
    ```bash
    roslaunch moveit_setup_assistant setup_assistant.launch
    ```

2. select **create new MoveIt configuration package**
3. in *load a URDF or COLLADA robot model* select **browse** and insert the path of the URDF/XACRO model
4. then, click on Load Files. 
    
    The output on the shell should be like this one:
    ```
    [ INFO] [1655802997.218924200]: Loaded robot robot model.
    [ INFO] [1655802997.220294700]: Setting Param Server with Robot Description
    [ INFO] [1655802997.223659600]: Robot semantic model successfully loaded.
    [ INFO] [1655802997.223723900]: Setting Param Server with Robot Semantic Description
    [ INFO] [1655802997.231551900]: Loading robot model 'robot'...
    [ INFO] [1655802997.231619200]: No root/virtual joint specified in SRDF. Assuming fixed joint
    [ INFO] [1655802997.318320400]: Stereo is NOT SUPPORTED
    [ INFO] [1655802997.318484300]: OpenGL device: llvmpipe (LLVM 10.0.0, 256 bits)
    [ INFO] [1655802997.318557000]: OpenGl version: 3.1 (GLSL 1.4).
    [ INFO] [1655802997.397729300]: Loading robot model 'robot'...
    [ INFO] [1655802997.397788900]: No root/virtual joint specified in SRDF. Assuming fixed joint
    [ INFO] [1655802997.419479700]: Loading Setup Assistant Complete
    ```
    and the setup assistant should notify somethink like **Success!**
    
5. click on **self-collision** -> *Generate collision matrix* -> (radio, at the bottom of the window) *matrix view* -> check every checkbox in the matrix (we don't want collision in this example)
6. **skip virtual joints**
7. click on **planning groups** -> *Add Group*
    - name: `arm_group`
    - kinematic solver: *the first one in the dropdown*
    - group default planner: `RRT`
    - click on *add kinematic chain* -> base link: `root_link`; Tip link: `arm_link_04` -> Save

8. robot pose -> add pose -> pose name "init_pose" -> click on save
9. controllers -> add controller -> controller name: "arm_controller" -> type: "effort controller/joint trajectory controller" -> click on add planning group joints -> select "arm_group" (the only one defined for this robot) -> click on save -> click on the button with the longest ever name (on top of the window)
10. (*not strictly needed*) click on simulation -> here you can see the URDF generated model
11. click on author information -> insert your data (also fake f you're not interested in a professional project)
12. click on configuration files -> for me, the path `/root/ros_moveit_ws/src/arm_urdf/arm_urdf_moveit` is good -> click on generate package -> *the editor complains that no end effect has been defined, and that there are no virtual joints*; just skip them by pressing OK. **Configuration Package generated Successfully**: you can exit the setup assistant. 

**Remember to compile the package!** Simply use `catkin_make --only-pkg-with-deps <target_package>`. See [this Post](https://answers.ros.org/question/54178/how-to-build-just-one-package-using-catkin_make/). 

## Try the model

Just to make sure that it appears (and "works") as expected, the setup assistant generates a particular launch file allowing to try out the model in RViz:

```bash
roslaunch arm_urdf_moveit demo.launch
```
