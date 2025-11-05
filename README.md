*ubuntu 20.04 LTS with ROS Noetic.*



```bash
sudo apt install git
```



```bash
pip install conan==1.59.0
conan remote add conancenter https://center.conan.io
```



```bash
sudo apt install python-is-python3 \
ros-noetic-amcl \
ros-noetic-base-local-planner \
ros-noetic-map-server \
ros-noetic-move-base \
ros-noetic-navfn \
libgoogle-glog-dev
```



```bash
git clone https://github.com/ai-winter/ros_motion_planning.git
```



```bash
 cd scripts/
 ./build.sh  # you may need to install catkin-tools using: sudo apt install python-catkin-tools
```



```bash
cd scripts/
./main.sh
```

```bash
cd scripts/
./killpro.sh
```



```bash
rosrun sim_env goal_publisher.py
```



```
ros_motion_planner
├── 3rd
├── docs
├── docker
├── assets
├── scripts
└── src
    ├── core
    │   ├── common
    │   ├── path_planner
    │   └── controller
    ├── sim_env             # simulation environment
    │   ├── config
    │   ├── launch
    │   ├── maps
    │   ├── meshes
    │   ├── models
    │   ├── rviz
    │   ├── urdf
    │   └── worlds
    ├── plugins
    │   ├── dynamic_rviz_config
    │   ├── dynamic_xml_config
    │   ├── gazebo_plugins
    │   ├── map_plugins
    │   └── rviz_plugins
    └── user_config         # user configure file
```



### 全局规划器

|    Planner     |                      Animation                       |
| :------------: | :--------------------------------------------------: |
|  **Dijkstra**  |     ![dijkstra_ros.gif](assets/dijkstra_ros.gif)     |
|    **A\***     |       ![a_star_ros.gif](assets/a_star_ros.gif)       |
|    **JPS**     |          ![jps_ros.gif](assets/jps_ros.gif)          |
| **Hybrid A\*** | ![hybrid_astar_ros.gif](assets/hybrid_astar_ros.gif) |
|    **RRT**     |          ![rrt_ros.gif](assets/rrt_ros.gif)          |

### 局部规划器

| Planner |             Animation              |
| :-----: | :--------------------------------: |
| **PID** | ![pid_ros.gif](assets/pid_ros.gif) |
| **DWA** | ![dwa_ros.gif](assets/dwa_ros.gif) |
| **MPC** | ![mpc_ros.gif](assets/mpc_ros.gif) |

### 曲线生成器

|     Planner     |                         Animation                          |
| :-------------: | :--------------------------------------------------------: |
|   **Dubins**    | ![dubins_curve_python.png](assets/dubins_curve_python.png) |
| **Reeds-Shepp** |  ![reeds_shepp_python.png](assets/reeds_shepp_python.gif)  |

