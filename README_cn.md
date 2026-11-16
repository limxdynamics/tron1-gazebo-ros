<p align="center">
  <img src="doc/tron1-gazebo-ros-banner.png" alt="tron1-gazebo-ros：TRON1 点足、双足（带踝）和轮足三种形态，均可在 ROS 1 Noetic 的 Gazebo 中仿真" width="100%">
</p>

<p align="center">
  <a href="README.md">English</a> | <b>中文</b>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-2f6feb" alt="License: Apache-2.0"></a>
  <img src="https://img.shields.io/badge/ROS-Noetic-2f6feb" alt="ROS Noetic">
  <img src="https://img.shields.io/badge/Ubuntu-20.04-2f6feb" alt="Ubuntu 20.04">
  <img src="https://img.shields.io/badge/simulator-Gazebo-2f6feb" alt="Gazebo">
  <a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_qr.png"><img src="https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1-%E5%BC%80%E5%8F%91%E8%80%85%E7%A4%BE%E5%8C%BA-07C160?logo=wechat&logoColor=white" alt="微信开发者社区"></a>
</p>
<p align="center"><sub>合作采购请联系 <a href="mailto:opensource@limxdynamics.com">opensource@limxdynamics.com</a></sub></p>

# tron1-gazebo-ros

> **TRON1 开源生态的一部分。** 上手路线和其他 TRON1 仓库：[TRON1 快速上手](https://github.com/limxdynamics/limxdynamics/blob/main/doc/quickstart_cn.md#tron1)。

**面向 ROS 1 Noetic 的 LimX TRON1 双足机器人 Gazebo 仿真。** 在电脑上开发和测试 TRON1 控制器，同一份代码再直接跑到真机上。

## 亮点

- **仿真与真机同一套接口。** Gazebo 插件在 `127.0.0.1` 上提供与真实 TRON1 相同的 LimX SDK 接口，基于 [`limxsdk-lowlevel`](https://github.com/limxdynamics/limxsdk-lowlevel) 写的控制器改个 IP 就能上真机。
- **覆盖 TRON1 全部足型。** 点足、双足（带踝）、轮足模型均来自 [`tron1-robot-description`](https://github.com/limxdynamics/tron1-robot-description)，用 `ROBOT_TYPE` 选择。
- **真实地形扫描入仿真。** `mixed_terrain` 场景加入了来自 `assets/real2sim` 的斜坡台阶、碎石堆和碰撞块。
- **控制器需要的信号都有。** 插件输出关节状态、IMU 和足端触地，并可配置指令延迟（`config/default_point_foot.yaml`）。
- **SDK 预编译。** `limxsdk-sim` 自带 amd64、aarch64、arm32 和 Windows 的库，SDK 部分无需编译。

## 机器人型号

| | 型号 | 说明 | 驱动自由度 | `ROBOT_TYPE` |
| :-: | --- | --- | :-: | --- |
| <img src="doc/model-pf.png" width="320" alt="TRON1 点足"> | **点足** | 球形足端，每条腿外展、髋、膝三个关节 | 6 | `PF_TRON1A` `PF_TRON1B` `PF_P441A` `PF_P441B` `PF_P441C` `PF_P441C2` |
| <img src="doc/model-sf.png" width="320" alt="TRON1 双足"> | **双足（Sole）** | 增加踝关节和平底足 | 8 | `SF_TRON1A` `SF_TRON1B` |
| <img src="doc/model-wf.png" width="320" alt="TRON1 轮足"> | **轮足** | 以驱动轮代替足端 | 8 | `WF_TRON1A` `WF_TRON1B` |

型号与自由度来自 `tron1-robot-description`；图片由其 MuJoCo 模型以同一相机和灯光渲染。

## 工作原理

<p align="center">
  <img src="doc/tron1-gazebo-ros-how-it-works-cn.png" alt="Gazebo 场景、ros_control 硬件插件和 127.0.0.1 上的 limxsdk-sim 与基于 limxsdk-lowlevel 的控制器交换状态和指令；同一控制器可通过 10.192.1.2 连接真实 TRON1" width="100%">
</p>

## 仿真场景

| 场景 | 启动命令 | 内容 |
| --- | --- | --- |
| 空场景 | `roslaunch pointfoot_gazebo empty_world.launch` | 平地，附带关节状态和机器人状态发布节点 |
| 混合地形 | `roslaunch pointfoot_gazebo mixed_terrain.launch` | 斜坡台阶、碎石堆和碰撞块（real2sim 资产） |

![Gazebo 中的混合地形场景](doc/mixed_terrain.jpg)

## 安装与运行

### 1. 搭建开发环境

我们推荐在 Ubuntu 20.04 操作系统上建立基于 ROS Noetic 的算法开发环境。ROS 提供了一系列工具和库，如核心库、通信库和仿真工具（如 Gazebo），极大地便利了机器人算法的开发、测试和部署。这些资源为用户提供了一个丰富而完整的算法开发环境。

ROS Noetic 安装请参考文档：https://wiki.ros.org/noetic/Installation/Ubuntu ，选择“ros-noetic-desktop-full”进行安装。ROS Noetic 安装完成后，Bash 终端输入以下 Shell 命令，安装开发环境所依赖的库：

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

### 2. 创建工作空间

可以按照以下步骤，创建一个算法开发工作空间：

- 打开一个 Bash 终端。

- 创建一个新目录来存放工作空间。例如，可以在用户的主目录下创建一个名为“limx_ws”的目录：

  ```bash
  mkdir -p ~/limx_ws/src
  ```

- 下载运动控制开发接口：

  ```bash
  cd ~/limx_ws/src
  git clone https://github.com/limxdynamics/limxsdk-lowlevel.git
  ```

- 下载 Gazebo 仿真器：

  ```bash
  cd ~/limx_ws/src
  git clone https://github.com/limxdynamics/tron1-gazebo-ros.git
  ```

- 下载机器人模型描述文件

  ```bash
  cd ~/limx_ws/src
  git clone https://github.com/limxdynamics/tron1-robot-description.git robot-description
  ```

- 编译工程：

  ```bash
  cd ~/limx_ws
  catkin_make install
  ```

- 选择机器人类型

  - 通过 Shell 命令 `tree -L 1 src/robot-description/pointfoot` 列出可用的机器人类型：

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

  - 以`PF_P441C`（请根据实际机器人类型进行替换）为例，设置机器人型号类型：

    ```bash
    echo 'export ROBOT_TYPE=PF_P441C' >> ~/.bashrc && source ~/.bashrc
    ```

- 运行仿真
  - 空场景

    ```bash
    source install/setup.bash
    roslaunch pointfoot_gazebo empty_world.launch
    ```
  - 混合地形场景
    ```bash
    roslaunch pointfoot_gazebo mixed_terrain.launch
    ```

- 运行控制例程，确保仿真器中机器人有运动，说明仿真环境搭建完成：

  ```bash
  source install/setup.bash
  rosrun limxsdk_lowlevel pf_groupJoints_move
  ```

  ![TRON1 在 Gazebo 中运动关节](doc/simulator.gif)

## 下一步

- 在 ROS 1 的 Gazebo 中运行训练好的 RL 行走策略：[`tron1-rl-deploy-ros`](https://github.com/limxdynamics/tron1-rl-deploy-ros)。
- 使用 ROS 2：[`tron1-gazebo-ros2`](https://github.com/limxdynamics/tron1-gazebo-ros2)。

## 许可证

见 [LICENSE](LICENSE)。
