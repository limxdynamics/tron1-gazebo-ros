<p align="center">
  <img src="doc/tron1-gazebo-ros-banner.png" alt="tron1-gazebo-ros: the TRON1 point-foot, sole-foot and wheel-foot bipeds, all simulated in Gazebo with ROS 1 Noetic" width="100%">
</p>

<p align="center">
  <b>English</b> | <a href="README_cn.md">中文</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-2f6feb" alt="License: Apache-2.0"></a>
  <img src="https://img.shields.io/badge/ROS-Noetic-2f6feb" alt="ROS Noetic">
  <img src="https://img.shields.io/badge/Ubuntu-20.04-2f6feb" alt="Ubuntu 20.04">
  <img src="https://img.shields.io/badge/simulator-Gazebo-2f6feb" alt="Gazebo">
  <a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_qr.png"><img src="https://img.shields.io/badge/WeChat-Developer%20Community-07C160?logo=wechat&logoColor=white" alt="WeChat Community"></a>
</p>
<p align="center"><sub>For partnership and procurement inquiries, contact <a href="mailto:opensource@limxdynamics.com">opensource@limxdynamics.com</a></sub></p>

# tron1-gazebo-ros

> **Part of the TRON1 open-source ecosystem.** Where to start and the other TRON1 repositories: [TRON1 quick start](https://github.com/limxdynamics/limxdynamics/blob/main/doc/quickstart.md#tron1).

**Gazebo simulation of the LimX TRON1 biped for ROS 1 Noetic.** Develop and test a TRON1 controller on your desktop, then run the same code on the real robot.

## Highlights

- **Sim and robot share one interface.** The Gazebo plugin serves the same LimX SDK API as the real TRON1 on `127.0.0.1`, so a controller built on [`limxsdk-lowlevel`](https://github.com/limxdynamics/limxsdk-lowlevel) moves to hardware by changing the IP.
- **Every TRON1 foot type.** Point-foot, sole-foot and wheel-foot models load from [`tron1-robot-description`](https://github.com/limxdynamics/tron1-robot-description); pick one with `ROBOT_TYPE`.
- **Real-world terrain, scanned in.** The `mixed_terrain` world adds sloped stairs, rubble and a collision block from `assets/real2sim`.
- **The signals a controller needs.** The plugin reports joint state, IMU and foot contacts, with a configurable command delay (`config/default_point_foot.yaml`).
- **Prebuilt SDK.** `limxsdk-sim` ships libraries for amd64, aarch64, arm32 and Windows; nothing to compile on the SDK side.

## Robot models

| | Model | Description | Actuated DoF | `ROBOT_TYPE` |
| :-: | --- | --- | :-: | --- |
| <img src="doc/model-pf.png" width="320" alt="TRON1 point-foot"> | **Point foot** | Biped with ball feet: abduction, hip and knee per leg | 6 | `PF_TRON1A` `PF_TRON1B` `PF_P441A` `PF_P441B` `PF_P441C` `PF_P441C2` |
| <img src="doc/model-sf.png" width="320" alt="TRON1 sole-foot"> | **Sole foot** | Adds an ankle joint and flat feet | 8 | `SF_TRON1A` `SF_TRON1B` |
| <img src="doc/model-wf.png" width="320" alt="TRON1 wheel-foot"> | **Wheel foot** | Driven wheels in place of feet | 8 | `WF_TRON1A` `WF_TRON1B` |

Models and DoF come from `tron1-robot-description`; images are rendered from its MuJoCo models with the same camera and lighting.

## How it works

<p align="center">
  <img src="doc/tron1-gazebo-ros-how-it-works.png" alt="Gazebo world, ros_control hardware plugin and limxsdk-sim on 127.0.0.1 exchange state and commands with your limxsdk-lowlevel controller; the same controller reaches the real TRON1 at 10.192.1.2" width="100%">
</p>

## Simulation scenes

| World | Launch | What's in it |
| --- | --- | --- |
| Empty | `roslaunch pointfoot_gazebo empty_world.launch` | Flat ground, joint state and robot state publishers |
| Mixed terrain | `roslaunch pointfoot_gazebo mixed_terrain.launch` | Sloped stairs, rubble and a collision block (real2sim assets) |

![Mixed terrain world in Gazebo](doc/mixed_terrain.jpg)

## Set up and run

### 1. Set up the Development Environment

Install ROS Noetic: Set up a ROS Noetic-based algorithm Development Environment on the Ubuntu 20.04 operating system. For installation, please refer to the documentation: https://wiki.ros.org/noetic/Installation/Ubuntu , and choose "ros-noetic-desktop" for installation. After the installation of ROS Noetic is completed, enter the following Shell commands in the Bash end point to install the libraries required by the Development Environment:

```bash
sudo apt-get update
sudo apt install ros-noetic-urdf \
                 ros-noetic-kdl-parser \
                 ros-noetic-urdf-parser-plugin \
                 ros-noetic-hardware-interface \
                 ros-noetic-controller-manager \
                 ros-noetic-controller-interface \
                 ros-noetic-controller-manager-msgs \
                 ros-noetic-control-msgs \
                 ros-noetic-ros-control \
                 ros-noetic-gazebo-* \
                 ros-noetic-robot-state-* \
                 ros-noetic-joint-state-* \
                 ros-noetic-rqt-gui \
                 ros-noetic-rqt-controller-manager \
                 ros-noetic-plotjuggler* \
                 cmake build-essential libpcl-dev libeigen3-dev libopencv-dev libmatio-dev \
                 python3-pip libboost-all-dev libtbb-dev liburdfdom-dev liborocos-kdl-dev -y
```

### 2. Create Workspace

You can create an algorithm development workspace by following these steps:
- Open a Bash end point.
- Create a new directory to store the workspace. For example, you can create a directory named "limx_ws" under the user's home directory:

  ```bash
  mkdir -p ~/limx_ws/src
  ```

- Download the Motion Control Development Interface:

  ```bash
  cd ~/limx_ws/src
  git clone https://github.com/limxdynamics/limxsdk-lowlevel.git
  ```

- Download Gazebo Simulator:

  ```bash
  cd ~/limx_ws/src
  git clone https://github.com/limxdynamics/tron1-gazebo-ros.git
  ```

- Download the robot model description file

  ```bash
  cd ~/limx_ws/src
  git clone https://github.com/limxdynamics/tron1-robot-description.git robot-description
  ```

- Compile Project:

  ```bash
  cd ~/limx_ws
  catkin_make install
  ```

- Select robot type

  - List available robot types via the Shell command `tree -L 1 src/robot-description/pointfoot`:

    ```
    src/robot-description/pointfoot
    ├── PF_P441A
    ├── PF_P441B
    ├── PF_P441C
    ├── PF_P441C2
    ├── PF_TRON1A
    ├── PF_TRON1B
    ├── SF_TRON1A
    ├── SF_TRON1B
    ├── WF_TRON1A
    └── WF_TRON1B
    ```

  - Taking `PF_P441C` (please replace it according to the actual robot type) as an example, set the robot model type:

    ```bash
    echo 'export ROBOT_TYPE=PF_P441C' >> ~/.bashrc && source ~/.bashrc
    ```

- Run the simulation:

  - empty_world
    ```bash
    source install/setup.bash
    roslaunch pointfoot_gazebo empty_world.launch
    ```
  - mixed_terrain
    ```bash
    roslaunch pointfoot_gazebo mixed_terrain.launch
    ```

- Run the control routine to ensure that the robot in the simulator is moving, indicating that the simulation environment has been successfully set up:

  ```bash
  source install/setup.bash
  rosrun limxsdk_lowlevel pf_groupJoints_move
  ```

  ![TRON1 moving its joints in Gazebo](doc/simulator.gif)

## Next steps

- Run a trained RL walking policy in Gazebo with ROS 1: [`tron1-rl-deploy-ros`](https://github.com/limxdynamics/tron1-rl-deploy-ros).
- Using ROS 2 instead: [`tron1-gazebo-ros2`](https://github.com/limxdynamics/tron1-gazebo-ros2).

## License

See [LICENSE](LICENSE).
