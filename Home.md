# ros2_4_naoOS Documentation

Welcome to the official documentation for **ros2_4_naoOS** (also known as `pepper_os_humble`).

This project provides a complete, modern robotics runtime featuring **ROS 2 Humble Hawksbill**, **naoqi_driver2**, and an **embedded AI/machine learning stack** running natively onboard the **SoftBank Robotics Pepper (2.5)** and **NAO** humanoid robots.

---

## Overview & Key Highlights

Running modern robotics software on Pepper and NAO is notoriously difficult due to the legacy **32-bit x86 (i686) NAOqi OS**, ancient GNU C library (glibc 2.14–2.19), and custom Linux kernel. Standard ROS 2 Humble requires 64-bit Ubuntu 22.04 and modern compilers.

**ros2_4_naoOS** solves this challenge through an isolated **Gentoo Prefix 32-bit sysroot** that installs into `/home/nao/gentoo` and maps dynamically to `/tmp/gentoo`.

```mermaid
flowchart TD
    subgraph Host["NAOqi OS (Robot Hardware)"]
        Kernel["Linux Kernel (32-bit i686 / Atom)"]
        NaoqiD["NAOqi Daemon & HAL (ALMotion, ALVideo, ALTextToSpeech)"]
        BaseFS["Base RootFS (/ - Read Only / Legacy Glibc)"]
    end

    subgraph Prefix["Gentoo Prefix Sysroot (/tmp/gentoo -> /home/nao/gentoo)"]
        Toolchain["GCC 11.4 • Python 3.11 • Glibc 2.37 • Boost 1.78 • OpenCV"]
        ROS2Core["ROS 2 Humble Core (FastDDS • rclcpp • rclpy • tf2)"]
        NaoqiDriver["naoqi_driver2 & naoqi_bridge_msgs2 (libqi 3.0)"]
        AIStack["AI Stack: Vosk/Kaldi ASR • ONNX Runtime • TFLite • spaCy"]
        CustomApp["User Application Layer (ROS 2 Nodes & Scripts)"]
    end

    subgraph Network["DDS / Network Layer"]
        DDS["DDS Multicast / Unicast (FastDDS)"]
        RemotePC["Workstation / Remote PC (RViz2 • Navigation • Teleop)"]
    end

    Kernel --> BaseFS
    BaseFS --> Prefix
    NaoqiD <-->|libqi C++17 bindings| NaoqiDriver
    NaoqiDriver --> ROS2Core
    ROS2Core <--> AIStack
    ROS2Core <--> CustomApp
    ROS2Core <-->|wlan0 / eth0| DDS
    DDS <--> RemotePC
```

### Why ros2_4_naoOS?

* **No Firmware Flashing Required**: Runs entirely in user space inside `/home/nao`. Base system files remain untouched and the installation can be removed at any time simply by deleting the directory.
* **Modern Toolchain**: Upgraded to **GCC 11.4** and **Python 3.11**, enabling modern C++17/C++20 standards and the latest Python libraries.
* **Native ROS 2 Humble**: Full DDS node-to-node communication directly from the robot. No clunky ROS 1-to-ROS 2 bridges needed.
* **Fully Embedded AI**:
  * **Vosk / Kaldi ASR**: Low-latency, offline, onboard speech-to-text with models optimized for Intel Atom architecture.
  * **ONNX Runtime (v1.15.1)**: Deep learning model inference on 32-bit x86.
  * **TensorFlow Lite (v2.16.0)**: Lightweight embedded vision and audio inference.
  * **Natural Language Processing**: spaCy 3.7.4 with generic BLIS backend and Transformers support.
* **Plug & Play**: A pre-compiled ~2GB compressed image is available for immediate deployment without spending days compiling from source.

---

## Software Stack Summary

| Component | Version | Role / Details |
| :--- | :--- | :--- |
| **Base Robot OS** | NAOqi OS 2.5.5.5 | Intel Atom 32-bit (i686 architecture) |
| **Prefix Sysroot** | Gentoo Prefix 32-bit | Isolated runtime located at `/tmp/gentoo` |
| **Compiler & Base Tools** | GCC 11.4.1, CMake 3.26+, Git | Modern C++17/20 compilation support |
| **Python Environment** | Python 3.11.x | pip, numpy 1.22.2, colcon, catkin_pkg |
| **Robotics Middleware** | **ROS 2 Humble Hawksbill** | Core libraries, `rclcpp`, `rclpy`, `tf2`, FastDDS |
| **Robot Driver** | `naoqi_driver2` | Bridges NAOqi API (`libqi-3.0`) with ROS 2 topics/services |
| **Speech Recognition** | Vosk API & Kaldi | High-accuracy offline ASR with custom Atom CBLAS |
| **Deep Learning** | ONNX Runtime 1.15.1 & TFLite 2.16 | Embedded inference engines (custom i686 wheels) |
| **NLP** | spaCy 3.7.4 (`en_core_web_sm`) | Semantic text processing and intent parsing |
| **Vision / Multimedia** | OpenCV 4.7+, GStreamer 1.22 | Camera capture, compression, and frame processing |

---

## Documentation Index

Explore the comprehensive guides below:

1. **[[Quick Start Guide|Quick-Start-Guide]]**  
   Fast-track installation using the ready-to-run release archive. Have ROS 2 running on your Pepper in under 15 minutes.

2. **[[Architecture & Design|Architecture-&-Design]]**  
   Deep dive into the Gentoo Prefix design, memory model, compiler patches, and isolation strategy.

3. **[[Robot Setup & Deployment|Robot-Setup-&-Deployment]]**  
   Prerequisites, disk space verification, network configuration (`PEPPER_IP`), file transfer, and `.bash_profile` setup.

4. **[[Building from Scratch|Building-from-Scratch]]**  
   Step-by-step instructions for rebuilding the entire environment using Docker multi-stage builds.

5. **[[ROS 2 & naoqi_driver2 Usage|ROS-2-&-naoqi_driver2-Usage]]**  
   Launching the driver, viewing robot topics, subscribing to sensors, controlling joints, and connecting remote RViz2.

6. **[[Embedded AI & Perception|Embedded-AI-&-Perception]]**  
   Using Vosk offline speech recognition, text-to-speech, ONNX Runtime, TensorFlow Lite, and spaCy on the robot.

7. **[[API & CLI Reference|API-&-CLI-Reference]]**  
   Complete dictionary of shell aliases, helper scripts, environment variables, and pre-compiled Python wheels.

8. **[[Troubleshooting & FAQ|Troubleshooting-&-FAQ]]**  
   Fixing SSL errors (2014 clock), `libqi.so` collisions, memory constraints, `mimick` compilation issues, and DDS multicast quirks.

---

## Release Downloads

A ready-to-deploy plug-and-play archive is hosted on Google Drive:

* **Download**: [pepper_os.tar.lzma (Google Drive)](https://drive.google.com/file/d/1pW4Q36QXR29MyWEb5wtkeABo-9eMvh5G/view?usp=sharing)
* **Archive Size**: ~2.1 GB compressed (expands to ~8.0 GB on ext3)

---

## Acknowledgments

This project is heavily inspired by the pioneering work of **[Sam Pfeiffer](https://github.com/awesomebytes)** on [ros_overlay_on_gentoo_prefix_32b](https://github.com/awesomebytes/ros_overlay_on_gentoo_prefix_32b) and Docker images for Pepper robots.
