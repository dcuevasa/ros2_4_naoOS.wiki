# API & CLI Reference

This document serves as an exhaustive reference for all shell aliases, scripts, environment variables, pre-compiled wheels, and core ROS 2 packages included in **ros2_4_naoOS**.

---

## 1. Shell Aliases

Defined inside `/home/nao/.bash_profile`:

| Alias | Command Underneath | Description |
| :--- | :--- | :--- |
| `nao_driver` | `ros2 launch naoqi_driver naoqi_driver.launch.py nao_ip:=$ROS_IP network_interface:=$MACHINE_INTERFACE` | Starts the `naoqi_driver2` node with auto-detected network parameters. |
| `wake` | `qicli call ALMotion.wakeUp` | Powers on motors and sets Pepper into an upright standing posture. |
| `rest` | `qicli call ALMotion.rest` | Safely powers down motors and crouches Pepper into a secure resting posture. |
| `straight` | `sh ~/.local/share/scripts/set_my_pepper_straight.sh` | Moves Head, Hips, and Knees to neutral `0.0` angles and disables breathing animation. |
| `say "<text>"` | `sh ~/.local/share/scripts/ALsay.sh "$1"` | Uses NAOqi `ALTextToSpeech` to speak text aloud through the onboard speakers. |
| `vision_services` | `sh ~/.local/share/scripts/vision_services.sh` | Starts background polling loop for object and human posture detection services. |
| `splan "<plan>"` | `rostopic pub /pnp/planToExec std_msgs/String "data:'$1'" -1` | Sends a target PetriNetPlan name to the PNPros execution bridge. |
| `cdws` | `cd ~/robobreizh_pepper_ws/` | Quickly navigates to the application workspace directory. |
| `humble` | Sources `~/ros2_humble/install/local_setup.bash` and `~/catkin_ros2/install/local_setup.bash` | Re-sources the active ROS 2 Humble workspace environment. |
| `pip` | `pip3` | Aliases pip to Python 3.11's pip. |
| `ll` | `ls -l` | Standard detailed directory listing. |
| `tree` | `tree -L 2` | Lists directory structure up to 2 levels deep. |
| `..` | `cd ..` | Moves up one directory level. |

---

## 2. Bundled Scripts

Located in `/home/nao/.local/share/scripts/`:

### `set_my_pepper_straight.sh`
Resets joint positions to calibrate sensors and camera alignments:
```bash
qicli call ALMotion.setAngles "HeadPitch" 0.0 0.1
qicli call ALMotion.setAngles "HeadYaw" 0.0 0.1
qicli call ALMotion.setAngles "KneePitch" 0.0 0.1
qicli call ALMotion.setAngles "HipPitch" -0.1 0.1
qicli call ALMotion.setAngles "HipRoll" 0.0 0.1
qicli call ALMotion.setBreathEnabled "Body" 0
```

### `ALsay.sh`
Minimal wrapper around `ALTextToSpeech`:
```bash
qicli call ALTextToSpeech.say "$1"
```

### `start_task.sh`
Interactive launcher for predefined robot tasks:
* **Syntax**: `start_task (-l|-h) TASK_NAME [door]`
* **Tasks**: `receptionist`, `find_my_mates`, `restaurant`, `gpsr`, `carry_my_luggage`, `store_groceries`.

### `kill_all_robobreizh_process.sh`
Process cleaner for hanging task and vision nodes:
```bash
ps -aux | grep robobreizh_pepper | awk '{print $2}' | xargs kill -9
```

### `vision_services.sh`
Recurring query loop for detection services:
```bash
while true
do
    time rosservice call /robobreizh/perception_pepper/object_detection_service "{entries_list:[data: 'ALL']}" && \
    time rosservice call robobreizh/perception_pepper/person_features_detection_posture "{entries_list:{ obj:[data: ''], distanceMaximum: 5.0}}"
    sleep 10
done
```

---

## 3. Environment Variables

| Variable | Typical Value | Purpose |
| :--- | :--- | :--- |
| `EPREFIX` | `/tmp/gentoo` | Root path of the active Gentoo Prefix sysroot. |
| `ROS_IP` | `192.168.x.x` | Auto-detected IP address of the robot (`eth0` or `wlan0`). |
| `ROS_NETWORK_INTERFACE` | `wlan0` or `eth0` | Network adapter bound for ROS 2 DDS communication. |
| `LD_LIBRARY_PATH` | `/tmp/gentoo/usr/lib/python3.11/site-packages/qi:...` | Ensures Python `qi` library takes precedence over system libraries. |
| `PNP_LIBRARY` | `/home/nao/.local/bin/usr/local/lib/` | Shared library directory for PetriNetPlans engine. |
| `ROS_LANG_DISABLE` | `genlisp:geneus` | Disables legacy Lisp and EusLisp ROS code generators to speed up builds. |

---

## 4. Pre-Compiled Python Wheels (`wheels/`)

The repository includes custom-compiled Python 3.11 32-bit x86 (`linux_i686`) wheels:

| Wheel Filename | Version | Description & Optimization |
| :--- | :--- | :--- |
| `onnxruntime-1.15.1-cp311-cp311-linux_i686.whl` | 1.15.1 | ONNX inference engine built with SSE/SSE4.1 flags. |
| `tflite_runtime-2.16.0-cp311-cp311-linux_i686.whl` | 2.16.0 | TensorFlow Lite runtime optimized for Intel Silvermont/Atom CPU. |
| `qi-3.1.0-cp311-cp311-linux_i686.whl` | 3.1.0 | Official `libqi-python` bindings for Python 3.11 and NAOqi IPC. |
| `blis-0.9.1-cp311-cp311-linux_i686.whl` | 0.9.1 | BLAS-like linear algebra library built with generic x86 target. |
| `spacy-3.7.4-cp311-cp311-linux_i686.whl` | 3.7.4 | Advanced Natural Language Processing library. |

---

## 5. Core ROS 2 Packages

Installed inside `~/ros2_humble/` and `~/catkin_ros2/`:

* **`naoqi_driver`**: Primary hardware driver node bridging NAOqi to ROS 2.
* **`naoqi_bridge_msgs2`**: Message definitions (`JointAnglesWithSpeed`, `TactileTouch`, `HeadTouch`, etc.).
* **`vision_opencv` / `cv_bridge`**: Bridge between ROS 2 Image messages and OpenCV `cv::Mat`.
* **`libqi-release` & `libqicore-release`**: ROS 2 packaging of the Aldebaran Qi messaging framework.
* **`rclcpp` & `rclpy`**: C++ and Python client libraries for ROS 2.
* **`tf2` & `tf2_ros`**: Coordinate transform library.
