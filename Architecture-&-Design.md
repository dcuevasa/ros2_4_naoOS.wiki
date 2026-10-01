# Architecture & Design

This document details the engineering design, system constraints, isolation strategy, and component hierarchy of **ros2_4_naoOS**.

---

## 1. The Core Engineering Challenge

SoftBank Robotics' humanoid robots—**Pepper (v1.8 / 2.5)** and **NAO (v5 / v6)**—run **NAOqi OS**, an operating system tailored for proprietary robotics control. While stable for factory behaviors, it presents severe limitations for modern robotics research:

1. **32-bit x86 (i686) Intel Atom Architecture**:
   * Standard ROS 2 releases (Foxy, Galactic, Humble, Iron, Jazzy) are exclusively distributed for **64-bit (x86_64 and arm64)**.
   * 32-bit x86 support is non-existent in Tier 1 / Tier 2 ROS binary distributions.
2. **Legacy C Runtime (Glibc)**:
   * NAOqi OS 2.5 provides an ancient GNU C Library (`glibc` 2.14 to 2.19).
   * Modern ROS 2 Humble binaries and GCC 11+ require `glibc >= 2.35`. Upgrading the host's `/lib/libc.so.6` is impossible without breaking the proprietary closed-source `naoqi-bin` daemon and bricking the robot's motor control layer.
3. **Hardware Instruction Set Limitations**:
   * The Intel Atom CPU on Pepper lacks advanced vector extensions (**no AVX or AVX2**).
   * Compiling modern ML frameworks (TensorFlow, PyTorch, ONNX) with default toolchains generates illegal instruction (`SIGILL`) faults.
4. **Filesystem Constraints**:
   * Root (`/`) is mounted read-only or with very limited space.
   * User storage is in `/home/nao` formatted as ext3, typically offering ~25 GB total capacity.

---

## 2. The Solution: Isolated Gentoo Prefix

Instead of modifying the robot's base root filesystem or running an emulated virtual machine, **ros2_4_naoOS** uses **Gentoo Prefix**.

```mermaid
flowchart TB
    subgraph HostSystem["Robot Hardware & Host Layer"]
        Hardware["Intel Atom CPU (i686) • 4GB RAM • ext3 Storage"]
        HostKernel["Host Linux Kernel (Custom 3.4 / 3.14)"]
        NaoqiDaemon["naoqi-bin Daemon (Proprietary ALMotion, ALMemory, DCM)"]
        HostGlibc["Host glibc 2.14 / 2.19 (Untouched in /lib)"]
    end

    subgraph SymlinkBridge["Filesystem Bridge"]
        HomeDir["/home/nao/gentoo (Physical Storage)"]
        TmpLink["/tmp/gentoo (Standardized Dynamic Link)"]
        HomeDir -.->|Softlink| TmpLink
    end

    subgraph PrefixSysroot["Gentoo Prefix Sysroot (EPREFIX = /tmp/gentoo)"]
        ModernGlibc["Modern glibc 2.37 + ld-linux.so.2 (In-Prefix)"]
        ModernCompilers["GCC 11.4.1 • Python 3.11.x • Boost 1.78 • CMake"]
        ROS2Humble["ROS 2 Humble Hawksbill (Built from Source)"]
        DriverWorkspace["catkin_ros2: naoqi_driver2 • libqi 3.0 • bridge_msgs"]
        AIStack["Embedded AI: Vosk/Kaldi • ONNX Runtime • TFLite • spaCy"]
    end

    Hardware --> HostKernel
    HostKernel --> NaoqiDaemon
    HostKernel --> HostGlibc
    HostKernel --> HomeDir
    NaoqiDaemon <--->|libqi IPC socket 127.0.0.1:9559| DriverWorkspace
    TmpLink --> ModernGlibc
    ModernGlibc --> ModernCompilers
    ModernCompilers --> ROS2Humble
    ROS2Humble <--> DriverWorkspace
    ROS2Humble <--> AIStack
```

### Why Gentoo Prefix?

* **Relocatable User-Space Sysroot**: In Gentoo Prefix, every library and binary is compiled with a fixed prefix path (`$EPREFIX = /tmp/gentoo`) baked into ELF headers (`RPATH` and `RUNPATH`), and invokes its own dynamic linker (`/tmp/gentoo/lib/ld-linux.so.2`).
* **Zero Host Contamination**: It leaves the host `/lib`, `/usr`, `/bin`, and `/etc` completely untouched. If the prefix is removed, the robot remains in its pristine factory state.
* **Why `/tmp/gentoo`?**
  * When bootstrapping or compiling inside Docker containers, permissions across different usernames can conflict.
  * `/tmp` is universally writeable across all Linux distributions.
  * On Pepper, `/home/nao/gentoo` holds the files, and a simple symlink `ln -s /home/nao/gentoo /tmp/gentoo` satisfies all compiled hardcoded paths.

---

## 3. Subsystem Architecture

### 3.1 Toolchain & System Libraries

* **Compiler**: GCC 11.4.1 configured for target `i686-pc-linux-gnu`.
* **Python**: Python 3.11 with custom package isolated site-packages. Python 3.12 is explicitly unmerged to prevent dual-ABI conflicts with ROS 2 Humble packages.
* **Boost 1.78.0**: Built using custom Gentoo ebuilds (`ebuilds/dev-libs/boost`) with Python 3.11 bindings, required by `libqi` and ROS 2 middleware.
* **OpenCV 4.7.0**: Compiled directly from source with `-D PYTHON_INCLUDE_DIR=/tmp/gentoo/usr/include/python3.11`.
* **Asio 1.28.0**: Compiled from source to provide high-performance asynchronous I/O required by FastDDS and ROS 2 network layers.

### 3.2 ROS 2 Humble Build Configuration

ROS 2 Humble was compiled from the upstream `ros2.repos` with specific architectural adaptations for 32-bit systems:

1. **Excluded Incompatible Modules**:
   * `eclipse-cyclonedds`: Removed due to 32-bit atomic operations incompatibilities and memory alignment issues on ancient x86 kernels.
   * `eclipse-iceoryx`: Removed because shared memory zero-copy mechanisms rely on 64-bit pointer layouts.
   * `ros-visualization` / `rviz`: Removed to save ~3 GB of disk space and memory; visualization is offloaded to remote workstations.
   * `turtlesim` / `tf2_bullet` / `test_tf2`: Stripped to minimize build footprint.
2. **FastDDS as Default Middleware**:
   * Uses eProsima FastDDS configured for unicast/multicast UDP over `wlan0` / `eth0`.
3. **The `mimick_vendor` Patch**:
   * During ROS 2 compilation, the `mimick` testing package failed because its internal CMake scripts did not recognize 32-bit architectures.
   * Patched during build:
     ```cmake
     set (_ARCH "x86")
     ```

### 3.3 Hardware Abstraction: `naoqi_driver2`

The bridge between NAOqi and ROS 2 is structured as follows:

```mermaid
sequenceDiagram
    participant Robot as Pepper Hardware (Motors/Sensors)
    participant NAOqi as NAOqi Daemon (C++ ALMemory / ALMotion)
    participant LibQI as libqi v3.0 (C++17)
    participant Driver as naoqi_driver2 (ROS 2 Node)
    participant ROS2 as ROS 2 Topics (/joint_states, /cmd_vel)
    participant PC as Remote PC / RViz2

    Robot->>NAOqi: 100 Hz Hardware Sensor Update
    NAOqi->>LibQI: ALMemory::getDataList()
    LibQI->>Driver: Memory Callbacks & Frame Buffer
    Driver->>ROS2: Publish sensor_msgs/JointState, LaserScan, Image
    ROS2->>PC: DDS Network Broadcast
    PC->>ROS2: Publish geometry_msgs/Twist on /cmd_vel
    ROS2->>Driver: Subscribed /cmd_vel
    Driver->>LibQI: ALMotion::move()
    LibQI->>NAOqi: Motion Target
    NAOqi->>Robot: Motor Actuation
```

#### Key Components:
* **`libqi` (v3.0.0)**: Aldebaran's modern C++17 framework for interacting with NAOqi services over sockets.
* **`naoqi_bridge_msgs2`**: Custom message definitions for Pepper/NAO tactile sensors, LEDs, speech events, and status messages.
* **`naoqi_driver2`**: High-frequency ROS 2 node handling:
  * Joint state publishing (`/naoqi_driver/joint_states`)
  * Laser scan conversions (`/naoqi_driver/laser`)
  * IMU updates (`/naoqi_driver/imu/torso`)
  * Camera frame extraction (`/naoqi_driver/camera/front/image_raw`)
  * Motor command subscription (`/cmd_vel`)

---

## 4. Embedded AI Subsystem

Running AI models directly on the robot avoids network latency and allows operation in environments without Wi-Fi or internet access.

```mermaid
flowchart LR
    Mic["Microphones (4-mic array)"] --> ALAudio["ALAudioDevice"]
    ALAudio --> Vosk["Vosk + Kaldi ASR\n(Atom OpenBLAS)"]
    Vosk --> Text["Recognized Text"]
    Text --> Spacy["spaCy 3.7.4 NLP\n(Generic BLIS)"]
    Spacy --> Intent["Parsed Intent / Action Plan"]
    Intent --> PNP["PetriNetPlans Engine"]
    PNP --> Actions["Motion / Speech Commands"]

    Cam["Front / Bottom Cameras"] --> GStreamer["GStreamer / OpenCV"]
    GStreamer --> ONNX["ONNX Runtime / TFLite\n(SSE Optimized)"]
    ONNX --> Detections["Object / Person Detections"]
    Detections --> PNP
```

1. **Vosk / Kaldi Speech Recognition**:
   * Compiled against **OpenBLAS** with flags `OPENBLAS_TARGET=ATOM ONLY_CBLAS=1`.
   * OpenFST compiled with `-msse -mfpmath=sse` to utilize SSE vectorization without triggering missing AVX instructions.
   * Completely offline, local ASR with English small/medium models.
2. **ONNX Runtime (1.15.1)**:
   * Custom pre-compiled i686 wheel for Python 3.11.
   * Optimized with `CMAKE_CXX_FLAGS="-lstdc++ -msse -msse4.1 -mfpmath=sse"`.
3. **TensorFlow Lite (2.16.0)**:
   * Compiled specifically targeting Intel Silvermont/Atom CPU architecture.
4. **Natural Language Processing (spaCy 3.7.4)**:
   * Uses `BLIS_ARCH="generic"` to avoid CPU feature faults.
   * Includes the `en_core_web_sm` model for parsing commands and understanding semantic context.

---

## 5. Storage & Memory Footprint

To fit comfortably on Pepper's ~25 GB internal storage alongside NAOqi's factory files:

| Stage | Size | Note |
| :--- | :--- | :--- |
| **Initial Docker Build Footprint** | ~18 GB | Full build caches, git repositories, object files |
| **Post-Build Stripped Image** | ~8.0 GB | Cleaned `.git`, `__pycache__`, portage distfiles, docs |
| **Compressed Deployment Archive** | **~2.1 GB** | Compressed using parallel LZMA (`pxz`) |
| **Active RAM Usage (ROS 2 + Driver)** | ~350 MB | Low footprint leaves ~3.5 GB RAM for AI tasks |

---

## 6. Execution Lifecycle

1. User logs in via SSH (`ssh nao@$PEPPER_IP`).
2. `/home/nao/.bash_profile` executes:
   * Confirms `/tmp/gentoo` symlink exists.
   * Detects network interface and sets `ROS_IP` and `ROS_NETWORK_INTERFACE`.
   * Spawns `/tmp/gentoo/bin/bash` with cleaned environment via `env -i`.
   * Automatically sources `~/ros2_humble/install/local_setup.bash` and `~/catkin_ros2/install/local_setup.bash`.
   * Sets `LD_LIBRARY_PATH` to resolve `libqi.so` precedence.
3. System is immediately primed to run ROS 2 commands.
