cmake_minimum_required(VERSION 3.10)
project(unitree_lidar_ros2_vendor CXX)

find_package(ament_cmake REQUIRED)
find_package(ament_cmake_vendor_package REQUIRED)
find_package(unilidar_sdk2_vendor REQUIRED)

include(ExternalProject)

ament_vendor(unitree_lidar_ros2_vendor
  VCS_URL https://github.com/unitreerobotics/unilidar_sdk2.git
  VCS_VERSION v2.0.10
  SOURCE_SUBDIR unitree_lidar_ros2/src/unitree_lidar_ros2
)

ament_package()