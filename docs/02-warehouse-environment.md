# Lesson 02 — Create a Warehouse World in Gazebo Harmonic

> **Rebuild-from-scratch tutorial** for the ROS 2 Jazzy Autonomous Warehouse Robot project.  
> Platform: Ubuntu 24.04 LTS · ROS 2 Jazzy · Gazebo Harmonic.  
> Previous lesson: [01 — Workspace and packages](01-workspace-setup.md).

## Outcome

By the end of this lesson, one command should open a populated simulated warehouse containing a warehouse building, shelves, boxes and pallets, while ROS 2 receives simulation time on `/clock`.

```bash
ros2 launch warehouse_gazebo warehouse.launch.py
```

We originally built this environment interactively in Gazebo. The important difficulty was that **models appeared in the Entity Tree but fell through the visible warehouse floor**, because the world needed a working ground collision surface. This lesson includes that fix from the start.

## 1. WHAT are SDF, Gazebo Fuel and a ROS 2 launch file?

- **SDF (Simulation Description Format):** XML format for simulated worlds, models, links, lights, physics and plugins.
- **Gazebo Fuel:** A library of reusable 3D simulation assets. A *model* is not necessarily a complete *world*.
- **ROS 2 launch file:** Python entry point that starts Gazebo and supporting ROS processes together.
- **Visual geometry:** What appears on screen.
- **Collision geometry:** What the physics engine uses for contact. A visible floor can still fail to support falling objects.

## 2. WHY use reusable warehouse models?

Designing shelves, walls and boxes from primitive geometry is slow. We use Fuel for warehouse assets, while maintaining our own version-controlled SDF world, ROS launch configuration, robot and navigation logic.

### Planned objects

| Asset | Initial target |
|---|---:|
| Warehouse building | 1 |
| Picking shelves | 5 (we created several instances) |
| Pallet rack | 1 |
| Cardboard boxes | 8 |
| Standard pallets | 2 |

These counts describe the working experiment, not a fixed requirement. Actual placement depends on the building dimensions.

## 3. Prerequisites and installation

Complete [Lesson 01](01-workspace-setup.md), then in a fresh terminal:

```bash
source /opt/ros/jazzy/setup.bash
cd ~/warehouse_ws
sudo apt update
sudo apt install -y ros-jazzy-ros-gz-sim ros-jazzy-ros-gz-bridge
mkdir -p src/warehouse_gazebo/{worlds,launch,models,config}
```

Verify Gazebo:

```bash
gz sim --versions
ros2 pkg prefix ros_gz_sim
```

You need a graphical Linux session to use Gazebo's Resource Spawner.

## 4. Download the Open Robotics Warehouse model

Model source: [OpenRobotics — Warehouse on Gazebo Fuel](https://fuel.gazebosim.org/1.0/OpenRobotics/models/Warehouse).

```bash
gz fuel download -v 4 -u "https://fuel.gazebosim.org/1.0/OpenRobotics/models/Warehouse"
```

If the resource is already cached, it can be reused. The downloaded model is a **building model**, not a fully furnished warehouse world.

## 5. Create the world SDF (including physical floor)

Create `~/warehouse_ws/src/warehouse_gazebo/worlds/warehouse.sdf` with the following complete content:

```xml
<?xml version="1.0"?>
<sdf version="1.9">
  <world name="warehouse">
    <gravity>0 0 -9.81</gravity>

    <physics name="default_physics" type="ignored">
      <max_step_size>0.001</max_step_size>
      <real_time_factor>1.0</real_time_factor>
    </physics>

    <plugin filename="gz-sim-physics-system"
            name="gz::sim::systems::Physics"/>
    <plugin filename="gz-sim-user-commands-system"
            name="gz::sim::systems::UserCommands"/>
    <plugin filename="gz-sim-scene-broadcaster-system"
            name="gz::sim::systems::SceneBroadcaster"/>
    <plugin filename="gz-sim-sensors-system"
            name="gz::sim::systems::Sensors">
      <render_engine>ogre2</render_engine>
    </plugin>
    <plugin filename="gz-sim-imu-system"
            name="gz::sim::systems::Imu"/>

    <light name="sun" type="directional">
      <cast_shadows>false</cast_shadows>
      <pose>0 0 10 0 0 0</pose>
      <diffuse>0.8 0.8 0.8 1</diffuse>
      <specular>0.2 0.2 0.2 1</specular>
      <direction>-0.5 0.1 -0.9</direction>
    </light>

    <!-- Invisible collision plane: prevents objects falling through the visible floor. -->
    <!-- Adjust pose Z if the building's visible floor is not at Z=0. -->
    <model name="ground_plane">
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

    <include>
      <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Warehouse</uri>
      <name>warehouse_building</name>
      <pose>0 0 0 0 0 0</pose>
      <static>true</static>
    </include>
  </world>
</sdf>
```

The ground plane is **collision-only**, so it does not cover the building's visual textures. A 100 m square is a convenient initial size, not a measured building footprint. Only use this with the floor at Z=0; otherwise modify the ground model's pose.

## 6. Start paused and populate using the GUI

Start the base world **without `-r`**, so the simulation remains paused while you place objects:

```bash
gz sim -v 3 ~/warehouse_ws/src/warehouse_gazebo/worlds/warehouse.sdf
```

Inside Gazebo:

1. Open the plugin menu (top-right) and select **Resource Spawner**.
2. Browse Gazebo Fuel resources for **Picking Shelves**, **Pallet Rack**, **Cardboard Box** and **Pallet Standard**. Available resources and names can change.
3. Insert one shelf first. Select it using the Entity Tree; use transform/rotate tools to position it above the warehouse floor.
4. Repeat for shelves, boxes and pallets. Leave open aisles for future navigation. Initial target: at least 1.5–2.0 m aisle width for a roughly 0.45 m-wide robot.
5. If Gazebo exposes a static/dynamic model property, keep shelves and fixed storage static. Avoid changing the whole future robot to static.
6. Save using **Save World As**, to:
   `~/warehouse_ws/src/warehouse_gazebo/worlds/warehouse_populated.sdf`

**Important:** Confirm the saved file really exists:

```bash
ls -lh ~/warehouse_ws/src/warehouse_gazebo/worlds/warehouse_populated.sdf
```

Gazebo GUI saves may expand a Fuel model to a full `<model>` with machine-specific `file:///home/...` mesh paths, rather than preserving a short `<include>`. That world may run on your computer but **will not be portable to someone else's home directory**. See the portability section below.

## 7. Verify the populated world and model positions

Close any previous Gazebo process. Start the saved world without `-r` for a paused check:

```bash
gz sim -v 4 ~/warehouse_ws/src/warehouse_gazebo/worlds/warehouse_populated.sdf
```

In a second terminal:

```bash
gz model --list
gz model -m Picking_Shelves --pose
gz model -m cardboard_box --pose
```

Confirm that the objects are visible and have reasonable XYZ values. If present and stable, press **Play**; query the poses a second time to ensure Z remains near the floor, rather than decreasing continuously.

Also inspect the world model definitions:

```bash
python3 - <<'PY'
import xml.etree.ElementTree as ET

path = "src/warehouse_gazebo/worlds/warehouse_populated.sdf"
root = ET.parse(path).getroot()
for model in root.findall("./world/model"):
    print(model.get("name"), "pose=", model.findtext("pose"),
          "static=", model.findtext("static"))
PY
```

Run the Python snippet from `~/warehouse_ws`.

## 8. Make the ROS 2 launch file

Create `~/warehouse_ws/src/warehouse_gazebo/launch/warehouse.launch.py`:

```python
import os

from ament_index_python.packages import get_package_share_directory
from launch import LaunchDescription
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch_ros.actions import Node


def generate_launch_description():
    warehouse_pkg = get_package_share_directory("warehouse_gazebo")
    ros_gz_pkg = get_package_share_directory("ros_gz_sim")

    world_path = os.path.join(
        warehouse_pkg, "worlds", "warehouse_populated.sdf"
    )

    gazebo = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(
            os.path.join(ros_gz_pkg, "launch", "gz_sim.launch.py")
        ),
        launch_arguments={"gz_args": f"-r -v 3 {world_path}"}.items(),
    )

    clock_bridge = Node(
        package="ros_gz_bridge",
        executable="parameter_bridge",
        name="clock_bridge",
        arguments=["/clock@rosgraph_msgs/msg/Clock[gz.msgs.Clock"],
        output="screen",
    )

    return LaunchDescription([gazebo, clock_bridge])
```

- `-r`: starts the simulation running.
- `-v 3`: logging verbosity.
- `ros_gz_sim`: starts the simulator using its supported launch entry point.
- `ros_gz_bridge`: translates Gazebo `gz.msgs.Clock` into ROS `rosgraph_msgs/msg/Clock`.
- The `[` indicates Gazebo-to-ROS direction.

## 9. Install launch and world files with ament_cmake

The package must **install** non-code resources so `ros2 launch` can find them. Ensure the directories exist:

```bash
cd ~/warehouse_ws
mkdir -p src/warehouse_gazebo/{launch,worlds,models}
```

Minimal `src/warehouse_gazebo/CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.8)
project(warehouse_gazebo)

find_package(ament_cmake REQUIRED)

install(
  DIRECTORY launch worlds models
  DESTINATION share/${PROJECT_NAME}
)

ament_package()
```

Retain any other required existing project configurations rather than blindly replacing them. In `src/warehouse_gazebo/package.xml`, ensure these `<exec_depend>` entries exist *inside* the `<package>` element:

```xml
<exec_depend>ament_index_python</exec_depend>
<exec_depend>launch</exec_depend>
<exec_depend>launch_ros</exec_depend>
<exec_depend>ros_gz_sim</exec_depend>
<exec_depend>ros_gz_bridge</exec_depend>
<exec_depend>rosgraph_msgs</exec_depend>
```

## 10. Build, source and launch

Stop the manually launched Gazebo first. In a **fresh terminal**:

```bash
source /opt/ros/jazzy/setup.bash
cd ~/warehouse_ws

colcon build --packages-select warehouse_gazebo --symlink-install
source install/setup.bash

ls -l install/warehouse_gazebo/share/warehouse_gazebo/launch/
ls -l install/warehouse_gazebo/share/warehouse_gazebo/worlds/

ros2 launch warehouse_gazebo warehouse.launch.py
```

In another sourced terminal:

```bash
source /opt/ros/jazzy/setup.bash
source ~/warehouse_ws/install/setup.bash
gz model --list
ros2 topic echo /clock --once
```

Success means: populated world visible; shelf/box poses are stable; `/clock` publishes advancing timestamps.

## 11. Debugging diary: problems actually encountered

### A. Models listed but invisible

**Symptom:** `gz model --list` showed warehouse building, `Picking_Shelves`, `Pallet_Rack`, `cardboard_box` and `Pallet_Standard`, but they were invisible.

**Evidence:**

```text
gz model -m Picking_Shelves --pose
XYZ: [5.200950 6.966770 -1036900.000000]
```

That Z value means the shelf fell far below the world origin. The saved warehouse floor looked solid, but its collision surface did not support the objects. **Fix:** add an invisible ground plane with `<collision>` as shown in Step 5, then verify stability. This fix worked in our project.

**Robotics principle:** `<visual>` renders; `<collision>` governs physical contact. You must test both.

### B. Missing texture warning

```text
[GUI] [Err] Could not resolve file [cardboard_box.png]
```

The model's texture existed in the local Fuel cache at a path similar to:

```text
~/.gz/fuel/fuel.gazebosim.org/openrobotics/models/cardboard box/3/materials/textures/cardboard_box.png
```

This is a **separate resource-path issue**. Do not assume every missing shelf is caused by the texture warning. Fix the floor first; then inspect texture/material references if boxes have missing textures.

### C. `warehouse.launch.py` not found

```text
file 'warehouse.launch.py' was not found in the share directory of package 'warehouse_gazebo'
```

In our case the installed `launch/` directory existed but was **empty**. Ensure the source file exists and is saved:

```bash
ls -la ~/warehouse_ws/src/warehouse_gazebo/launch/
```

Confirm the CMake `install(DIRECTORY launch worlds models ...)` directive, rebuild and re-source:

```bash
cd ~/warehouse_ws
colcon build --packages-select warehouse_gazebo --symlink-install
source install/setup.bash
ls -la install/warehouse_gazebo/share/warehouse_gazebo/launch/
```

Do not delete `build/` and `install/` on every retry; usually a normal rebuild is sufficient.

### D. Stale AMENT/CMAKE prefix warnings

```text
The path '.../install/warehouse_gazebo' ... doesn't exist
```

This happened after deleting an installed package while the shell still referenced it. Open a **new terminal**, source `/opt/ros/jazzy/setup.bash`, rebuild and only then source `install/setup.bash`. Deleting install folders is not the normal development workflow.

## 12. Portability and reproducibility — important before sharing

**Current limitation:** Our GUI-saved `warehouse_populated.sdf` contains absolute references such as `file:///home/mr-cs/.gz/fuel/...`. These can break on a fresh laptop even if the world launches successfully on the original computer.

The preferred **portable end state** is to preserve the saved model names and poses but use versioned Fuel `<include>` resources instead of machine-specific expanded mesh paths:

```xml
<include>
  <uri>https://fuel.gazebosim.org/1.0/OpenRobotics/models/Warehouse/5</uri>
  <name>warehouse_building</name>
  <pose>0 0 0 0 0 0</pose>
  <static>true</static>
</include>
```

Use the *actual Fuel URL and version* for each shelf, box and pallet; the warehouse URI above is an illustration of a version-pinned model reference and must be tested. To convert the populated file safely, first extract its saved model names and poses, verify each model's original Fuel URL/license, then replace the expanded definitions individually and test in a clean environment. **Do not delete the working file until portability is verified.**

A practical short-term strategy is to commit the current world and document that it runs on its creator's machine, while tracking the portable Fuel conversion as unfinished. Avoid claiming the world is cross-machine reproducible until that test passes. Do not redistribute third-party meshes/textures without checking licenses.

## 13. Git and documentation

From the existing repository workspace:

```bash
cd ~/warehouse_ws
git status
git add README.md docs/01-workspace-setup.md docs/02-warehouse-environment.md \
  src/warehouse_gazebo/CMakeLists.txt src/warehouse_gazebo/package.xml \
  src/warehouse_gazebo/launch src/warehouse_gazebo/worlds
git diff --cached --stat
git commit -m "docs: document warehouse simulation and physics fixes"
git push origin main
```

Do **not** push `build/`, `install/` or `log/`. If GitHub documentation was edited online after your last local pull, use `git pull --rebase origin main` first (provided local changes are safely committed or stashed).

**Note:** The source files of your *running local workspace* are not automatically transferred to GitHub by editing this documentation. Push the real `src/warehouse_gazebo` files from your laptop separately, following the commands above.

## 14. Industry application and what we learned

- Reusing Fuel assets speeds up **digital twin** prototyping.
- Collision geometry, contact and gravity matter as much as visuals.
- A single reproducible launch entry point is the basis of **software-in-the-loop testing**.
- Package installation and build environments must be validated separately from source files.
- Portable resource references make simulation projects usable by other developers.

## 15. Exercises / verification

- [ ] Build the base warehouse in Gazebo.
- [ ] Insert a shelf, rack, boxes and pallets.
- [ ] Save and restart the populated world.
- [ ] Confirm a shelf's Z position remains stable after pressing Play.
- [ ] Confirm the populated launch file is installed under `share/warehouse_gazebo/launch/`.
- [ ] Run `ros2 launch warehouse_gazebo warehouse.launch.py`.
- [ ] Confirm `ros2 topic echo /clock --once` prints a timestamp.
- [ ] Identify any `file:///home/...` references that need portability cleanup.

**Next lesson:** Create a differential-drive AMR with Xacro, then integrate sensors and control.
