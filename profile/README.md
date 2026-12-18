# BlueROV2 Heavy tank simulation: repositories, dependencies and installation

## 1. Step-by-step installation

### 1.1 System prerequisites

```bash
sudo apt update && sudo apt install -y git curl wget gnupg lsb-release software-properties-common python3-pip
```

### 1.2 External ROS 2 packages

```bash
sudo apt install -y ros-humble-mavros-msgs ros-humble-joy ros-humble-teleop-twist-joy ros-humble-robot-state-publisher ros-humble-xacro ros-humble-tf2-ros ros-humble-tf2-geometry-msgs ros-humble-tf-transformations ros-humble-geodesy ros-humble-geographic-msgs ros-humble-interactive-markers ros-humble-rviz2 ros-humble-rviz-common ros-humble-rviz-rendering ros-humble-rviz-ogre-vendor ros-humble-rviz-default-plugins qtbase5-dev libyaml-cpp-dev python3-transforms3d
```

```bash
python3 -m pip install --user "numpy<2" scipy cvxpy osqp "transforms3d>=0.4"
```

`transforms3d` is installed from pip on purpose: the Ubuntu 22.04 apt version (0.3.1) uses
`np.float`, which the pip NumPy no longer has, and `watertank_tf_utils` crashes on start
with it.

### 1.3 Clone the workspace

```bash
mkdir -p ~/colcon_workspaces/smarc_ws/src && cd ~/colcon_workspaces/smarc_ws/src
```

```bash
git clone -b master git@github.com:PinchyFamily/mr_pinchy_interface.git
```

```bash
git clone -b master git@github.com:PinchyFamily/bluerov_sitl.git
```

```bash
git clone -b master git@github.com:PinchyFamily/bluerov_waypoint_rviz_plugin.git
```

Clone smarc2 **without** `--recursive` 

```bash
git clone -b humble git@github.com:ignaciotb/smarc2.git
```

Initialise only the three submodules the simulation needs:

```bash
cd ~/colcon_workspaces/smarc_ws/src/smarc2 && git submodule update --init external_packages/ROS-TCP-Endpoint simulation/SMARCUnity simulation/SMARCAssets
```

Move the two Unity submodules to the `ignaciotb` forks. smarc2 pins older commits
(`SMARCUnity` `187e5f4`, `SMARCAssets` `7c516dd`), from before the BlueROV2 Heavy prefab
got its corrected thruster configuration (SMARCAssets PR #246). The forks add:

- `SMARCAssets`: BlueROV2 Heavy dynamics (thrust, inertia, centre of mass, buoyancy) fitted
  to a pool recording of the real vehicle, a per-axis linear + quadratic `HydroDamping`
  component, and the IMU at 50 Hz like the real vehicle.
- `SMARCUnity`: the `KTHTank` scene with the vehicle, its thruster gains set to the fitted value.

```bash
cd ~/colcon_workspaces/smarc_ws/src/smarc2/simulation/SMARCUnity && git remote add ignaciotb git@github.com:ignaciotb/SMARCUnity.git && git fetch ignaciotb && git checkout d052804
```

```bash
cd ~/colcon_workspaces/smarc_ws/src/smarc2/simulation/SMARCAssets && git remote add ignaciotb git@github.com:ignaciotb/SMARCAssets.git && git fetch ignaciotb && git checkout fc60bc1
```

### 1.4 Build the ROS 2 packages

Build only the six packages the simulation uses (the rest of smarc2 has many extra
dependencies):

```bash
cd ~/colcon_workspaces/smarc_ws && source /opt/ros/humble/setup.bash && colcon build --symlink-install --packages-select brov_msgs ros_tcp_endpoint watertank_utils bluerov_sitl bluerov_waypoint_rviz_plugin mr_pinchy_interface
```

```bash
source ~/colcon_workspaces/smarc_ws/install/setup.bash
```

### 1.5 Unity

Install Unity Hub:

```bash
wget -qO - https://hub.unity3d.com/linux/keys/public | gpg --dearmor | sudo tee /usr/share/keyrings/Unity_Technologies_ApS.gpg > /dev/null
```

```bash
sudo sh -c 'echo "deb [signed-by=/usr/share/keyrings/Unity_Technologies_ApS.gpg] https://hub.unity3d.com/linux/repos/deb stable main" > /etc/apt/sources.list.d/unityhub.list'
```

```bash
sudo apt update && sudo apt install -y unityhub
```

Then, in the Unity Hub GUI:

1. Sign in and activate a (personal) licence.
2. Installs -> Install Editor -> version **6000.3.8f1** (Archive tab if not offered), with *Linux Build Support*.
3. Projects -> Add -> `~/colcon_workspaces/smarc_ws/src/smarc2/simulation/SMARCUnity`.
4. Open the project. The first import downloads the git/NuGet packages listed in
   section 1 and compiles shaders; it takes a long time.
5. Open `Assets/Scenes/KTHTank.unity`.
6. Robotics -> ROS Settings: protocol ROS2, ROS IP `127.0.0.1`, port `10000`.

### 1.6 Run

Terminal 1 (bridge, SITL, controllers, joystick teleop, tank TF):

```bash
source ~/colcon_workspaces/smarc_ws/install/setup.bash && ros2 launch mr_pinchy_interface bluerov2_sim_bringup.launch.py
```

Terminal 2 (RViz with tank and vehicle models):

```bash
source ~/colcon_workspaces/smarc_ws/install/setup.bash && ros2 launch mr_pinchy_interface bluerov2_tank_rviz.launch.py
```

Then press Play in Unity. Start the bring-up launch first so the TCP endpoint is
listening when Unity connects. A joystick is optional (deadman is RB); waypoints can
be sent from the RViz `WaypointNav` tool.

