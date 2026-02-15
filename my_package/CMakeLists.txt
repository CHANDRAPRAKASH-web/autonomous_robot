cmake_minimum_required(VERSION 3.5)
project(my_package)

# Default to C99
if(NOT CMAKE_C_STANDARD)
  set(CMAKE_C_STANDARD 99)
endif()

# Default to C++14
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 14)
endif()

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(std_msgs REQUIRED)

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
endif()

# ===== Existing executable =====
add_executable(reading_laser src/reading_laser.cpp)

ament_target_dependencies(
  reading_laser
  rclcpp
  std_msgs
  sensor_msgs
)

# ===== NEW executable (ADDED ONLY) =====
add_executable(moving_robot src/moving_robot.cpp)

ament_target_dependencies(
  moving_robot
  rclcpp
  geometry_msgs
)

# ===== NEW executable (Obstacle Avoidance) =====
add_executable(obstacle_avoidance src/obstacle_avoidance.cpp)

ament_target_dependencies(
  obstacle_avoidance
  rclcpp
  sensor_msgs
  geometry_msgs
)

# ===== Install launch files =====
install(DIRECTORY
  launch
  DESTINATION share/${PROJECT_NAME}/
)

# ===== Install executables =====
install(TARGETS
  reading_laser
  moving_robot
  obstacle_avoidance
  DESTINATION lib/${PROJECT_NAME}/
)

ament_package()
