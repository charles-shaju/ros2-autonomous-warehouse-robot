# Lesson 04 — Motor Control with ros2_control and Gazebo Harmonic

> **Environment:** Ubuntu 24.04 · ROS 2 Jazzy · Gazebo Harmonic  
> **Previously:** [Lesson 03 — AMR Xacro description](03-robot-description.md)  
> **Status:** Differential drive worked before geometry adjustments; model tilt and wheel–floor alignment have been corrected. **A final driving + odometry regression test after the floor fix is still pending.**

## Learning goals

Connect the custom two-wheeled warehouse AMR to Gazebo's simulated hardware, activate ROS 2 controllers, send body velocity commands, inspect odometry and understand the physics debugging that corrected the robot's contact with the warehouse floor.

## WHAT: How the control system works

| Component | What it does |
|---|---|
| **ros2_control** | Standard hardware-interface and controller framework |
| **gz_ros2_control** | Bridges Gazebo joint physics with ros2_control |
| **controller_manager** | Configures and activates controllers |
| **joint_state_broadcaster** | Publishes measured wheel joint state |
| **diff_drive_controller** | Maps body velocities to wheel velocities and estimates odometry |
| **robot_state_publisher** | Publishes robot frame transforms based on description and joint states |
| **ros_gz_bridge** | Makes Gazebo's simulation clock available to ROS nodes |

\`\`\`text
/diff_drive_controller/cmd_vel (TwistStamped)
                |
       diff_drive_controller
                |
     left/right wheel velocity
                |
          gz_ros2_control
                |
       Gazebo wheel joints
                |
  joint states + wheel odometry
                |
   /joint_states   /diff_drive_controller/odom
\`\`\`

## WHY: Differential-drive kinematics

For wheel radius \`r\`, separation \`L\`, linear velocity \`v\` and yaw rate \`ω\`:

\`\`\`text
ω_left  = (v - ω L/2) / r
ω_right = (v + ω L/2) / r
\`\`\`

Our initial design uses \`r = 0.10 m\`, \`L = 0.50 m\`. A straight command of \`0.2 m/s\` therefore requires approximately \`2 rad/s\` per wheel. Correct controller geometry is essential for odometry.

## 1. Dependencies

\`\`\`bash
source /opt/ros/jazzy/setup.bash
sudo apt update
sudo apt install -y ros-jazzy-ros2-control ros-jazzy-ros2-controllers \
  ros-jazzy-gz-ros2-control ros-jazzy-xacro \
  ros-jazzy-robot-state-publisher
cd ~/warehouse_ws
mkdir -p src/warehouse_description/config
\`\`\`

## 2. Update the robot Xacro

Open \`src/warehouse_description/urdf/warehouse_amr.urdf.xacro\`. The baseline robot is described in [Lesson 03](03-robot-description.md).

### Support geometry correction

Originally, the wheel axle was at X=0 and a rear caster at X=-0.22 m. The robot was observed settling with a pitch of **0.339837 rad (~19.5°)**. Moving both drive wheels forward improved the support arrangement; the corrected robot subsequently sat level.

Add a property:

\`\`\`xml
<xacro:property name="wheel_x" value="0.08"/>
\`\`\`

Inside the \`drive_wheel\` macro, replace the wheel joint origin with:

\`\`\`xml
<origin xyz="\${wheel_x} \${sign * wheel_separation / 2.0} \${wheel_z}"
        rpy="0 0 0"/>
\`\`\`

Do not change \`wheel_radius\` or \`wheel_separation\` to compensate for a floor-height problem.

If Xacro warns \`redefining global symbol: pi\`, delete the manually defined \`pi\` property (Xacro supplies it); \`\${pi/2}\` expressions can stay.

### Add ros2_control hardware declarations

Insert **before the final** \`</robot>\`:

\`\`\`xml
<ros2_control name="GazeboSimSystem" type="system">
  <hardware>
    <plugin>gz_ros2_control/GazeboSimSystem</plugin>
  </hardware>
  <joint name="left_wheel_joint">
    <command_interface name="velocity"/>
    <state_interface name="position"/>
    <state_interface name="velocity"/>
  </joint>
  <joint name="right_wheel_joint">
    <command_interface name="velocity"/>
    <state_interface name="position"/>
    <state_interface name="velocity"/>
  </joint>
</ros2_control>

<gazebo>
  <plugin filename="libgz_ros2_control-system.so"
          name="gz_ros2_control::GazeboSimROS2ControlPlugin">
    <parameters>/home/YOUR_USERNAME/warehouse_ws/install/warehouse_description/share/warehouse_description/config/controllers.yaml</parameters>
  </plugin>
</gazebo>
\`\`\`

**Path note:** Replace \`YOUR_USERNAME\` with your local account. This is a local-development path, **not portable across machines**. Check the exact installed package path using \`ros2 pkg prefix warehouse_description\`. A portable configuration should be developed and verified before declaring the project clone-and-run ready.

The wheel names must match the actual Xacro joints: \`left_wheel_joint\` and \`right_wheel_joint\`.

## 3. Create the controller configuration

Save this as \`src/warehouse_description/config/controllers.yaml\`:

\`\`\`yaml
controller_manager:
  ros__parameters:
    update_rate: 100
    use_sim_time: true
    joint_state_broadcaster:
      type: joint_state_broadcaster/JointStateBroadcaster
    diff_drive_controller:
      type: diff_drive_controller/DiffDriveController

joint_state_broadcaster:
  ros__parameters:
    use_sim_time: true

diff_drive_controller:
  ros__parameters:
    use_sim_time: true
    left_wheel_names: [left_wheel_joint]
    right_wheel_names: [right_wheel_joint]
    wheel_separation: 0.50
    wheel_radius: 0.10
    odom_frame_id: odom
    base_frame_id: base_footprint
    enable_odom_tf: true
    publish_rate: 50.0
    open_loop: false
    position_feedback: true
    cmd_vel_timeout: 0.5
\`\`\`

This Jazzy differential-drive configuration expects \`geometry_msgs/msg/TwistStamped\` at \`/diff_drive_controller/cmd_vel\`.

Ensure \`src/warehouse_description/CMakeLists.txt\` installs the \`config\` directory, in addition to existing \`urdf\`, \`launch\` and \`rviz\` directories:

\`\`\`cmake
install(
  DIRECTORY urdf launch rviz config
  DESTINATION share/\${PROJECT_NAME}
)
\`\`\`

Add the necessary \`<exec_depend>\` entries in \`package.xml\` for \`gz_ros2_control\`, \`controller_manager\`, \`joint_state_broadcaster\` and \`diff_drive_controller\`.

## 4. Build and validate

\`\`\`bash
source /opt/ros/jazzy/setup.bash
cd ~/warehouse_ws
colcon build --packages-select warehouse_description warehouse_gazebo --symlink-install
source install/setup.bash

ros2 run xacro xacro src/warehouse_description/urdf/warehouse_amr.urdf.xacro \
  -o /tmp/warehouse_amr.urdf
check_urdf /tmp/warehouse_amr.urdf
grep -A 5 'libgz_ros2_control' /tmp/warehouse_amr.urdf
ls -l "$(ros2 pkg prefix warehouse_description)/share/warehouse_description/config/controllers.yaml"
\`\`\`

A successful URDF parse means the file is structurally valid; it does not establish that the physics or controller interfaces work.

## 5. Critical fix — Warehouse visible floor vs collision floor

We encountered two separate physical problems:

### A. Robot pitched by 19.5°

Previously:

\`\`\`text
XYZ: [1.173500 -0.028205 0.005719]
RPY: [0.000000 0.339837 0.858590]
\`\`\`

After moving the drive-wheel axle forward 0.08 m, the robot settled with pitch close to zero. The geometry change improved stability in our test, although no independent load-distribution measurement was made.

### B. Wheels appeared sunk into the floor

We had added an invisible \`ground_plane\` after the shelves fell through the warehouse's rendered floor. Its initial collision surface was at Z=0, but the **visual** warehouse floor was higher.

To estimate the mismatch, we placed temporary **visual-only** height markers at roughly 0–1 cm (red), 5 cm (green), 10 cm (blue) and 15 cm (yellow). Only the yellow marker appeared above the rendered floor. This supported a floor-height interval near 10–15 cm, though markers at different X positions cannot provide a precise measurement.

We tested the collision ground-plane at **Z = 0.125 m**; the user visually confirmed proper wheel contact, and the settled robot pose became:

\`\`\`text
Model: warehouse_amr
XYZ: [3.000000 -0.000000 0.124999]
RPY: [-0.000000 0.000000 -0.000000]
\`\`\`

**Working fix for this particular warehouse placement:**

Edit \`src/warehouse_gazebo/worlds/warehouse_populated.sdf\` and update the **existing** \`ground_plane\` model:

\`\`\`xml
<model name="ground_plane">
  <pose>0 0 0.125 0 0 0</pose>
  <static>true</static>
  <link name="ground_link">
    <collision name="ground_collision">
      <geometry>
        <plane>
          <normal>0 0 1</normal>
          <size>100 100</size>
        </plane>
      </geometry>
    </collision>
  </link>
</model>
\`\`\`

Do **not** add a duplicate ground plane. Remove temporary visual markers \`floor_height_reference\`, \`height_05cm\`, \`height_10cm\`, \`height_15cm\` after measuring. Leave the collision.

Make a backup first and validate your edited file:

\`\`\`bash
cd ~/warehouse_ws
cp src/warehouse_gazebo/worlds/warehouse_populated.sdf \
  /tmp/warehouse_before_final_floor_fix.sdf
gz sdf -k src/warehouse_gazebo/worlds/warehouse_populated.sdf
\`\`\`

**Caution:** 0.125 m is not a universal ground-plane setting. It is the working observed offset for our specific Fuel warehouse model, and other models may need a different value.

## 6. Start the simulation in order

Stop previously running Gazebo instances, especially old headless servers:

\`\`\`bash
pgrep -af 'gz sim|gz-sim'
\`\`\`

Stop old launch terminals with Ctrl+C; if a server is unresponsive, terminate only its identified process PID. Don't start a second Gazebo server while one is stalled.

### Terminal 1 — Build and generate URDF

\`\`\`bash
source /opt/ros/jazzy/setup.bash
cd ~/warehouse_ws
colcon build --packages-select warehouse_description warehouse_gazebo --symlink-install
source install/setup.bash
ros2 run xacro xacro src/warehouse_description/urdf/warehouse_amr.urdf.xacro \
  -o /tmp/warehouse_amr.urdf
check_urdf /tmp/warehouse_amr.urdf
\`\`\`

### Terminal 2 — Robot description publisher

\`\`\`bash
source /opt/ros/jazzy/setup.bash
source ~/warehouse_ws/install/setup.bash
ros2 run robot_state_publisher robot_state_publisher \
  --ros-args \
  -p robot_description:="$(cat /tmp/warehouse_amr.urdf)" \
  -p use_sim_time:=true
\`\`\`

In our debugging, the Gazebo control plugin logged repeated \`Waiting for data on 'robot_description' topic\` messages. Starting the publisher **before spawning** helped make its description available. Verify with:

\`\`\`bash
ros2 topic info /robot_description -v
ros2 topic echo /robot_description --qos-durability transient_local --once
\`\`\`

Avoid running the joint-state GUI during live Gazebo wheel feedback.

### Terminal 3 — Populated warehouse

\`\`\`bash
source /opt/ros/jazzy/setup.bash
source ~/warehouse_ws/install/setup.bash
ros2 launch warehouse_gazebo warehouse.launch.py
\`\`\`

Ensure Gazebo is **playing, not paused**. Pausing previously made the robot remain at the spawn Z and appear to float.

### Terminal 4 — Spawn

\`\`\`bash
source /opt/ros/jazzy/setup.bash
source ~/warehouse_ws/install/setup.bash
ros2 run ros_gz_sim create \
  -world warehouse \
  -file /tmp/warehouse_amr.urdf \
  -name warehouse_amr \
  -x 3 -y 0 -z 0.40
\`\`\`

Use an unobstructed location. The \`-z 0.40\` is the **initial spawn height**; physics should settle the model near 0.125 m if the model reference frame and floor geometry are unchanged.

\`\`\`bash
gz model --list
gz model -m warehouse_amr --pose
\`\`\`

### Terminal 5 — Activate both controllers

\`\`\`bash
source /opt/ros/jazzy/setup.bash
source ~/warehouse_ws/install/setup.bash
ros2 control list_hardware_interfaces
ros2 run controller_manager spawner joint_state_broadcaster \
  --controller-manager /controller_manager
ros2 run controller_manager spawner diff_drive_controller \
  --controller-manager /controller_manager
ros2 control list_controllers
\`\`\`

Both should show \`active\`; if already active, do not spawn again.

## 7. Drive, stop and inspect odometry

### Forward

\`\`\`bash
ros2 topic pub -r 10 /diff_drive_controller/cmd_vel \
  geometry_msgs/msg/TwistStamped \
  '{header: {frame_id: base_footprint}, twist: {linear: {x: 0.1}, angular: {z: 0.0}}}'
\`\`\`

Press Ctrl+C to stop continuously publishing commands. The controller's timeout is configured to 0.5 seconds.

### Turn left

\`\`\`bash
ros2 topic pub -r 10 /diff_drive_controller/cmd_vel \
  geometry_msgs/msg/TwistStamped \
  '{header: {frame_id: base_footprint}, twist: {linear: {x: 0.0}, angular: {z: 0.4}}}'
\`\`\`

Use angular \`z: -0.4\` for right turns. Allow clearance around shelves.

### Feedback tests

\`\`\`bash
ros2 topic echo /joint_states --once
ros2 topic echo /diff_drive_controller/odom --once
ros2 topic hz /diff_drive_controller/odom
ros2 run tf2_ros tf2_echo odom base_footprint
\`\`\`

Expected: wheel positions/velocities and odometry update while driving; yaw changes during turns; robot remains level with proper wheel contact.

## 8. Troubleshooting diary

| Symptom | What we learned | Check / fix |
|---|---|---|
| Wheels visibly underground | Rendered warehouse floor was above our added collision surface | Set the **existing** floor collision plane to Z=0.125 m (confirmed locally) |
| Robot tilted at rest | Original wheel/caster support arrangement was marginal | Move drive-wheel joints forward 0.08 m; recheck level pose |
| Robot floating at its initial spawn Z | Gazebo was paused | Press Play and confirm sim time advances |
| \`redefining global symbol: pi\` | Manually redefining Xacro built-in constant | Remove manual \`pi\` property |
| \`controller_manager\` waiting on \`robot_description\` | Description topic unavailable at initialization | Start \`robot_state_publisher\` first; check \`/robot_description\` and QoS |
| Spawn said successful but \`gz model --list\` timed out | Entity creation accepted, but Gazebo server subsequently became unresponsive | Check for stale servers, capture logs, isolate physics vs plugin |
| Completely white GUI, no clock | Simulation or rendering stalled; a leftover \`gz sim server\` process was found | Stop the identified old server and restart a single instance |
| \`gz sim /tmp/amr_test_world.sdf\` reported Fuel fetch failure | Temporary test-world file was absent | Check \`ls -l\` before loading a temporary file |
| \`gz model --list\` works with warehouse only, times out after spawning | Robot insertion is implicated, not conclusive about root cause | Inspect Gazebo logs, description and physics, and test in an empty world |

**Avoid guessing numerical offsets repeatedly.** Use logs, model poses, collision displays and controlled tests.

### Useful diagnostics

\`\`\`bash
gz model --list
gz model -m warehouse_amr --pose
gz model -m ground_plane --pose
gz topic -l | grep -E 'clock|stats'
ros2 node list
ros2 topic info /robot_description -v
ros2 control list_controllers
ros2 control list_hardware_interfaces
\`\`\`

## 9. Verification checklist

- [x] Installed ROS 2 control packages
- [x] Integrated controllers and made the robot move in Gazebo
- [x] Identified and corrected standing pitch
- [x] Aligned visual warehouse floor and collision ground plane to Z=0.125 m
- [x] Visually confirmed robot contact and near-zero stationary roll/pitch
- [ ] Retest **forward and turning motion** after the final floor alignment
- [ ] Confirm wheel odometry and TF after the final floor alignment
- [ ] Replace machine-specific Fuel mesh paths and local controller YAML paths with a portable setup

## 10. Industry lessons

Real robotics teams separate simulation geometry, contact physics, controller interfaces and application motion commands. **A moving robot is not automatically a physically accurate robot**: wrong collisions and wheel parameters produce misleading odometry and unstable navigation.

The same debugging pattern applies to industrial digital twins, AMR deployment, hardware-in-the-loop testing, and robot commissioning.

## 11. Interview practice

1. How does \`diff_drive_controller\` calculate individual wheel speeds from linear/angular body velocity?
2. What's the difference between \`<visual>\` and \`<collision>\`? Why can a visible floor allow a robot to sink?
3. Why would \`controller_manager\` wait for \`/robot_description\`?
4. How would you distinguish a paused simulation, a broken controller and a physics collision fault?

**Next lesson:** LiDAR and IMU in Gazebo, ROS–Gazebo sensor bridges, RViz visualization, and a first obstacle-detection test.

### Official documentation

- [gz_ros2_control — ROS 2 Jazzy](https://control.ros.org/jazzy/doc/gz_ros2_control/doc/index.html)
- [diff_drive_controller — ROS 2 Jazzy](https://control.ros.org/jazzy/doc/ros2_controllers/diff_drive_controller/doc/userdoc.html)
