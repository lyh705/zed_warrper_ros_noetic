<h1 align="center">
   <img src="./images/Picto+STEREOLABS_Black.jpg" alt="Stereolabs" title="Stereolabs" /><br \>
   ROS Noetic Ninjemis 集成
</h1>

本软件包允许你在 ROS 中使用 ZED 立体相机。它可以输出相机的左右图像、深度图、点云和位姿信息，并支持同时使用多个 ZED 相机。

[更多信息](https://www.stereolabs.com/documentation/guides/using-zed-with-ros/introduction.html)

**注意：** `zed_interfaces` 包已从本仓库中移除，并迁移至独立的 [`zed-ros-interfaces` 仓库](https://github.com/stereolabs/zed-ros-interfaces)，以便在不需要安装完整包的远程地面站上更好地集成 ZED Wrapper。请按照[新的更新说明](https://github.com/stereolabs/zed-ros-wrapper#update-the-repository)更新你的仓库。更多信息请参阅 issue [#750](https://github.com/stereolabs/zed-ros-wrapper/issues/750)。

## 快速开始

- 首先，在 [stereolabs.com](https://www.stereolabs.com/developers/) 下载最新版本的 ZED SDK
- [安装](#构建仓库) ZED ROS Wrapper
- 更多信息请查看我们的 [ROS 文档](https://www.stereolabs.com/documentation/guides/using-zed-with-ros/introduction.html)。如果你想自定义 Wrapper，请查看 [ZED API 文档](https://www.stereolabs.com/developers/documentation/API/)

### 前置条件

- Ubuntu 20.04
- [ZED SDK **v4.1**](https://www.stereolabs.com/developers/) 及其依赖 [CUDA](https://developer.nvidia.com/cuda-downloads)
- [ROS Noetic](http://wiki.ros.org/noetic/Installation/Ubuntu)

### 构建仓库

zed_ros_wrapper 是一个 catkin 包，依赖以下 ROS 包：

 - roscpp
- image_transport
- rosconsole
- sensor_msgs
- stereo_msgs
- std_msgs
- std_srvs
- message_filters
- tf2_ros
- nodelet
- tf2_geometry_msgs
- message_generation
- diagnostic_updater    
- dynamic_reconfigure
- zed_interfaces

打开终端，克隆仓库，更新依赖并构建包：

    $ cd ~/catkin_ws/src
    $ git clone --recursive https://github.com/stereolabs/zed-ros-wrapper.git
    $ cd ../
    $ rosdep install --from-paths src --ignore-src -r -y
    $ catkin_make -DCMAKE_BUILD_TYPE=Release
    $ source ./devel/setup.bash

#### 更新本地仓库

要将仓库更新到最新版本，必须使用以下命令来获取 `zed-ros-wrapper` 及所有子模块的最新提交：

    $ git checkout master # 如果你不在主分支上
    $ git pull --recurse-submodules # 递归更新所有子模块

在使用 `catkin_make` 命令编译之前，请务必清除 catkin 工作空间的缓存，以确保一切正常运行：

    $ roscd
    $ cd ..
    $ rm -rf build devel
    $ catkin_make -DCMAKE_BUILD_TYPE=Release

### 运行 ZED Wrapper

启动 ZED 节点的命令如下：

ZED 相机：

    $ roslaunch zed_wrapper zed.launch
   
ZED Mini 相机：

    $ roslaunch zed_wrapper zedm.launch
   
ZED 2 相机：

    $ roslaunch zed_wrapper zed2.launch

ZED 2i 相机：

    $ roslaunch zed_wrapper zed2i.launch

ZED X 相机：

    $ roslaunch zed_wrapper zedx.launch

ZED X Mini 相机：

    $ roslaunch zed_wrapper zedxm.launch

 要在 Rviz 中查看 ZED 输出，只需运行：

    $ roslaunch zed_display_rviz display_zed.launch

如果你使用的是 ZED Mini 相机，请运行：

    $ roslaunch zed_display_rviz display_zedm.launch

如果你使用的是 ZED 2 相机，请运行：

    $ roslaunch zed_display_rviz display_zed2.launch

如果你使用的是 ZED 2i 相机，请运行：

    $ roslaunch zed_display_rviz display_zed2i.launch

如果你使用的是 ZED X 相机，请运行：

    $ roslaunch zed_display_rviz display_zedx.launch

如果你使用的是 ZED X Mini 相机，请运行：

    $ roslaunch zed_display_rviz display_zedxm.launch

### SVO 录制

[SVO 录制](https://www.stereolabs.com/docs/video/recording/) 可以通过调用 `start_svo_recording` 和 `stop_svo_recording` 服务来启动/停止。
`start_svo_recording` 服务需要一个 `zed_interfaces/set_svo_compression` 类型的参数：

- `svo_filename`：录制 SVO 文件的完整路径
- `compression_mode`：压缩模式（0 = RAW，1 = LOSSLESS，2 = LOSSY）

### 空间建图
可以通过在 `common.yaml` 文件中将参数 `mapping/mapping_enabled` 设置为 `true`，在节点启动时自动启用空间建图。
也可以通过调用 `start_3d_mapping` 和 `stop_3d_mapping` 服务来手动启用/禁用空间建图。

### 地理追踪（GNSS 融合）
ZED ROS Wrapper 不支持地理追踪模块。如果你需要此功能，请考虑迁移到 [ZED ROS2 Wrapper](https://github.com/stereolabs/zed-ros2-wrapper)。

### 诊断信息
ZED 节点会发布诊断信息，机器人系统可以通过 [diagnostic_aggregator 节点](http://wiki.ros.org/diagnostic_aggregator) 来使用这些信息。

使用 `rqt` 插件 `Runtime monitor`，可以获取所有诊断信息，检查节点是否按预期工作。

### 2D 模式
对于在平面上移动的机器人，可以激活"2D 模式"（参数 `tracking/two_d_mode`，位于 `common.yaml` 中）。
里程计和位姿的 Z 坐标值将固定为一个常量（参数 `tracking/fixed_z_value`，位于 `common.yaml` 中）。
横滚角、俯仰角及相关速度将固定为零。

## 示例与教程
我们提供了示例和教程，帮助你更好地理解如何使用 ZED Wrapper 以及如何将其集成到 ROS 框架中。
请参阅 [`zed-ros-examples` 仓库](https://github.com/stereolabs/zed-ros-examples)

### 示例
除了 Wrapper 本身和 Rviz 显示之外，还提供了一些示例来展示 ZED 与其他 ROS 包的接口：

- [RTAB-Map](http://introlab.github.io/rtabmap/)：参见 [zed_rtabmap_example](https://github.com/stereolabs/zed-ros-examples/tree/master/examples/zed_rtabmap_example/README.md)
- ROS Nodelet, `depthimage_to_laserscan`：参见 [zed_nodelet_example](https://github.com/stereolabs/zed-ros-examples/tree/master/examples/zed_nodelet_example/README.md)
- AR Track Alvar：参见 [zed_ar_track_alvar_example](https://github.com/stereolabs/zed-ros-examples/tree/master/examples/zed_ar_track_alvar_example/README.md)

### 教程

以下教程帮助你了解如何在 ROS 环境中使用 ZED 节点：

 - [图像订阅教程](https://github.com/stereolabs/zed-ros-examples/tree/master/tutorials/zed_video_sub_tutorial/README.md)
 - [深度订阅教程](https://github.com/stereolabs/zed-ros-examples/tree/master/tutorials/zed_depth_sub_tutorial/README.md)
 - [追踪订阅教程](https://github.com/stereolabs/zed-ros-examples/tree/master/tutorials/zed_tracking_sub_tutorial/README.md) 
 - [传感器数据订阅教程](https://github.com/stereolabs/zed-ros-examples/blob/master/tutorials/zed_sensors_sub_tutorial/README.md) 
 - [目标检测订阅教程](https://github.com/stereolabs/zed-ros-examples/blob/master/tutorials/zed_obj_det_sub_tutorial/README.md) 
