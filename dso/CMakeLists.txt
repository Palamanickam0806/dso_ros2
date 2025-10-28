cmake_minimum_required(VERSION 3.8)
project(dso)

# Use C++17 (works better with newer rclcpp)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_BUILD_TYPE Release)

add_compile_options(-Wall -Wextra -Wpedantic)

# Dependencies
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(std_msgs REQUIRED)
find_package(OpenCV REQUIRED)
find_package(Boost REQUIRED COMPONENTS thread system)
find_package(Eigen3 REQUIRED)
find_package(Pangolin REQUIRED)
find_package(PCL REQUIRED COMPONENTS common io)

set(DSO_PATH "/home/goktug/libraries/dso")

find_library(DSO_LIBRARY NAMES dso PATHS ${DSO_PATH}/build/lib)

include_directories(
  include
  ${Eigen3_INCLUDE_DIRS}
  ${PCL_INCLUDE_DIRS}
  ${OpenCV_INCLUDE_DIRS}
  ${DSO_PATH}/src
  ${DSO_PATH}/thirdparty/Sophus
)

link_directories(${PCL_LIBRARY_DIRS})
add_definitions(${PCL_DEFINITIONS})

# DSO node
add_executable(dso_ros src/dso_ros.cpp)
ament_target_dependencies(dso_ros
  rclcpp
  sensor_msgs
  std_msgs
  OpenCV
  Boost
  Eigen3
  Pangolin
)
target_link_libraries(dso_ros ${DSO_LIBRARY} ${PCL_LIBRARIES} Boost::thread Boost::system)

# Camera node
add_executable(camera src/camera.cpp)
ament_target_dependencies(camera
  rclcpp
  sensor_msgs
  std_msgs
  OpenCV
)

install(TARGETS dso_ros camera
  DESTINATION lib/${PROJECT_NAME}
)

install(
  DIRECTORY calibration
  DESTINATION share/${PROJECT_NAME}
)

ament_package()



