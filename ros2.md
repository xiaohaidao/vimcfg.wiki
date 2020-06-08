
## 搭建

### 安装ROS2

```
sudo apt update && sudo apt install curl gnupg2 lsb-release
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -
sudo sh -c 'echo "deb http://packages.ros.org/ros2/ubuntu bionic main" > /etc/apt/sources.list.d/ros2-latest.list'
sudo apt update
sudo apt install ros-dashing-desktop
sudo apt install ros-dashing-ros-base


```

### 加入环境


```
echo "source /opt/ros/dashing/setup.bash" >> ~/.bashrc
# echo "export ROS_DOMAIN_ID=<your domain id>" >> ~/.bashrc

```


### 安装、练习


```
sudo apt install ros-dashing-turtlesim

# check package
ros2 pkg executables turtlesim

sudo apt install ros-dashing-rqt-*

# run a turtle node
ros2 run turtlesim turtlesim_turtlesimnode
# gui control the turtle node
rqt
# keyboard controle the turtle node
ros2 run turtlesim turtle_teleop_key --ros-args --remap turtle1/cmd_vel:=turtle2/cmd_vel

```

## 概念

节点nodes

话题topics

服务services

参数parameters

行为actions

`ros2 lanch <package_name> <launch.py>`

`ros2 doctor`

## 创建个人package


增加ROS环境: `source /opt/ros/<distro>setup.bash`

ament作为编译系统，colcon作为构建工具，用CMake或Python

```
colcon: sudo apt install python3-colcon-common-extensions
      : pip install -U colcon-common-extensions
```

workspace_folder/
    src/
        my_package1/
            CMakeLists.txt
            package.xml
        my_package2/
            CMakeLists.txt
            package.xml

创建新的package:
cmake: `ros2 pkg create --build-type ament_cmake <package_name>`
cmake: `ros2 pkg create --build-type ament_cmake --node-name <node_name> <package_name>`
python: `ros2 pkg create --build-type ament_python <package_name>`
python: `ros2 pkg create --build-type ament_python --node-name <node_name> <package_name>`

编译构建：`colcon build`

`. install/setup.bash`增加当前包到环境，运行`ros2 run my_package my node`

### 创建publisher的node

参照cpp：
`wget -O publisher_member_function.cpp https://raw.githubusercontent.com/ros2/examples/master/rclcpp/topics/minimal_publisher/member_function.cpp`

`package.xml`增加：
```
<depend>rclcpp</depend>
<depend>std_msgs</depend>

```
`CMakeLists.txt`增加：

```
find_package(rclcpp REQUIED)
find_package(std_msgs REQUIRED)

add_executable(talker src/publisher_member_function.cpp)
ament_target_dependencies(talker rclcpp std_msgs)

install(TARGETS
  talker
  DESTINATION lib/${PROJECT_NAME})
```

### 创建subscriber的node

`wget -O subscriber_member_function.cpp https://raw.githubusercontent.com/ros2/examples/master/rclcpp/topics/minimal_subscriber/member_function.cpp`

```
add_executable(listener src/subscriber_member_function.cpp)
ament_target_dependencies(listener rclcpp std_msgs)

install(TARGETS
  talker
  listener
  DESTINATION lib/${PROJECT_NAME})
```


### 创建service

`ros2 pkg create --build-type ament_cmake cpp_srvcli --dependencies rclcpp example_interfaces`

add_two_ints_server.cpp:
```C++
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/srv/add_two_ints.hpp"

#include <memory>

void add(const std::shared_ptr<example_interfaces::srv::AddTwoInts::Request> request,
          std::shared_ptr<example_interfaces::srv::AddTwoInts::Response>      response)
{
  response->sum = request->a + request->b;
  RCLCPP_INFO(rclcpp::get_logger("rclcpp"), "Incoming request\na: %ld" " b: %ld",
                request->a, request->b);
  RCLCPP_INFO(rclcpp::get_logger("rclcpp"), "sending back response: [%ld]", (long int)response->sum);
}

int main(int argc, char **argv)
{
  rclcpp::init(argc, argv);

  std::shared_ptr<rclcpp::Node> node = rclcpp::Node::make_shared("add_two_ints_server");

  rclcpp::Service<example_interfaces::srv::AddTwoInts>::SharedPtr service =
    node->create_service<example_interfaces::srv::AddTwoInts>("add_two_ints", &add);

  RCLCPP_INFO(rclcpp::get_logger("rclcpp"), "Ready to add two ints.");

  rclcpp::spin(node);
  rclcpp::shutdown();
}
```

CMakeLists.txt增加：
```
add_executable(server src/add_two_ints_server.cpp)
ament_target_dependencies(server
rclcpp example_interfaces)

install(TARGETS
  server
  DESTINATION lib/${PROJECT_NAME})
```

### 创建client

add_two_ints_client.cpp:
```c++
#include "rclcpp/rclcpp.hpp"
#include "example_interfaces/srv/add_two_ints.hpp"

#include <chrono>
#include <cstdlib>
#include <memory>

using namespace std::chrono_literals;

int main(int argc, char **argv)
{
  rclcpp::init(argc, argv);

  if (argc != 3) {
      RCLCPP_INFO(rclcpp::get_logger("rclcpp"), "usage: add_two_ints_client X Y");
      return 1;
  }

  std::shared_ptr<rclcpp::Node> node = rclcpp::Node::make_shared("add_two_ints_client");
  rclcpp::Client<example_interfaces::srv::AddTwoInts>::SharedPtr client =
    node->create_client<example_interfaces::srv::AddTwoInts>("add_two_ints");

  auto request = std::make_shared<example_interfaces::srv::AddTwoInts::Request>();
  request->a = atoll(argv[1]);
  request->b = atoll(argv[2]);

  while (!client->wait_for_service(1s)) {
    if (!rclcpp::ok()) {
      RCLCPP_ERROR(rclcpp::get_logger("rclcpp"), "Interrupted while waiting for the service. Exiting.");
      return 0;
    }
    RCLCPP_INFO(rclcpp::get_logger("rclcpp"), "service not available, waiting again...");
  }

  auto result = client->async_send_request(request);
  // Wait for the result.
  if (rclcpp::spin_until_future_complete(node, result) ==
    rclcpp::executor::FutureReturnCode::SUCCESS)
  {
    RCLCPP_INFO(rclcpp::get_logger("rclcpp"), "Sum: %ld", result.get()->sum);
  } else {
    RCLCPP_ERROR(rclcpp::get_logger("rclcpp"), "Failed to call service add_two_ints");
  }

  rclcpp::shutdown();
  return 0;
}
```

CMakeLists.txt增加：
```
add_executable(client src/add_two_ints_client.cpp)
ament_target_dependencies(client
  rclcpp example_interfaces)

```

### 自定义msg和srv

用rosidl工具自动生成，.action是ROS2另一个能自定义的借口

Num.msg:
```
int64 num
```

AddThreeInt.srv:
```
int64 a
int64 b
int64 c
---
int64 sum
```

CMakeLists.txt
```
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
    "msg/Num.msg"
    "srv/AddThreeInt.srv"
)

```

package.xml:
```
<build_depend>rosidl_defaut_generators</build_depend>
<exec_depend>rosidl_default_runtime</exec_depend>
<member_of_group>rosidl_interface_packages</member_of_group>
```

### parameter的使用

```
继承rclcpp::Node类
this->declare_parameter<T>("my_parameter", "world")
this->get_parameter("my_parameter", string_)

```
