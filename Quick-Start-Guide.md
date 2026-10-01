# Quick Start Guide

This guide walks you through deploying the ready-to-use **ros2_4_naoOS** pre-compiled archive onto your Pepper or NAO robot. In under 15 minutes, you will have native **ROS 2 Humble** and **naoqi_driver2** running onboard.

---

## Prerequisites

Before starting, verify the following:

1. **Hardware**: SoftBank Robotics **Pepper (v1.8 / 2.5)** or **NAO (v5 / v6)** powered on and connected to the same local area network (LAN / Wi-Fi) as your PC.
2. **Access**: Working SSH access to the `nao` user on the robot (default password is usually `nao`).
3. **Storage**: At least **8 GB** of free disk space in `/home/nao` on the robot's internal ext3 filesystem.
4. **Local Tools**: `ssh`, `scp`, and `curl` or a web browser on your development PC.

---

## Step 1: Configure Robot IP

On your local development PC, export the robot's IP address:

```bash
export PEPPER_IP=192.168.1.100  # Replace with your robot's actual IP
```

> [!TIP]
> Add `export PEPPER_IP=192.168.1.100` to your computer's `~/.bashrc` or `~/.zshrc` so you never have to retype the address.

---

## Step 2: Check Robot Disk Space

Log into the robot and check available space:

```bash
ssh nao@$PEPPER_IP
df -h /home
```

Example output:
```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda3        25G  8.2G   16G  35% /home
```

If the available space (`Avail`) is **greater than 8 GB**, you are good to proceed. If space is tight, remove old logs and packages from `/home/nao/.local/share/PackageManager/` or old recordings.

Exit the SSH session:
```bash
exit
```

---

## Step 3: Download Pre-built Archive

Download the pre-compiled plug-and-play archive (~2.1 GB):

* **Direct Google Drive Link**: [pepper_os.tar.lzma](https://drive.google.com/file/d/1pW4Q36QXR29MyWEb5wtkeABo-9eMvh5G/view?usp=sharing)

Alternatively, if downloading via terminal tools with Google Drive file IDs, save the file as `pepper_os.tar.lzma` on your PC.

---

## Step 4: Transfer to Robot

Copy the archive directly into `/home/nao/` on the robot:

```bash
# From the folder containing pepper_os.tar.lzma on your PC:
scp pepper_os.tar.lzma nao@$PEPPER_IP:/home/nao/
```

> [!NOTE]
> Transferring over 5 GHz Wi-Fi or a Gigabit Ethernet cable (`eth0`) is significantly faster (~3–5 minutes) than standard 2.4 GHz Wi-Fi.

---

## Step 5: Extract the Environment

SSH into the robot and uncompress the archive:

```bash
ssh nao@$PEPPER_IP

# Unpack the archive into /home/nao
tar -J -xvf ./pepper_os.tar.lzma

# Clean up the compressed archive to reclaim 2.1 GB of space
rm ./pepper_os.tar.lzma
```

This extraction will populate:
* `/home/nao/gentoo/` — Gentoo Prefix 32-bit sysroot
* `/home/nao/ros2_humble/` — ROS 2 Humble compiled binaries and libraries
* `/home/nao/catkin_ros2/` — `naoqi_driver2` and bridge workspace
* `/home/nao/.local/` — Speech models, libraries, and helper scripts
* `/home/nao/.bash_profile` — Automatic environment activator

---

## Step 6: Log In & Verify Prefix Shell

Close your SSH connection and reconnect. The robot's updated `.bash_profile` will automatically detect the prefix and launch the modern shell:

```bash
exit
ssh nao@$PEPPER_IP
```

You should see the startup banner:
```text
Softlink to this Gentoo Prefix in /tmp/gentoo does not exist, creating it...
Entering ROS Pepperfix /tmp/gentoo
```

Verify your active environment:
```bash
# Check Python version (should be 3.11.x)
python3 --version

# Check ROS 2 CLI
ros2 --version
```

---

## Step 7: Test ROS 2 Pub/Sub

Let's test ROS 2 inter-process communication using the built-in C++ demo nodes.

### Terminal 1: Publisher
Open an SSH terminal on Pepper:
```bash
ssh nao@$PEPPER_IP
ros2 run demo_nodes_cpp talker
```

You will see:
```text
[INFO] [1697001234.567890123] [talker]: Publishing: 'Hello World: 1'
[INFO] [1697001235.567890123] [talker]: Publishing: 'Hello World: 2'
```

![ROS 2 Talker](assets/ros2_talker.png)

### Terminal 2: Subscriber
Open a second SSH terminal on Pepper:
```bash
ssh nao@$PEPPER_IP
ros2 run demo_nodes_cpp listener
```

You will see the received messages:
```text
[INFO] [1697001234.570123456] [listener]: I heard: [Hello World: 1]
[INFO] [1697001235.570123456] [listener]: I heard: [Hello World: 2]
```

![ROS 2 Listener](assets/ros2_listener.png)

> [!TIP]
> You can also test the Python equivalent by replacing `demo_nodes_cpp` with `demo_nodes_py`.

---

## Step 8: Start naoqi_driver2

To connect ROS 2 directly to Pepper's motors, sensors, and cameras, start the driver:

```bash
nao_driver
```

*(This alias automatically detects whether Pepper is using `eth0` or `wlan0` and executes `ros2 launch naoqi_driver naoqi_driver.launch.py`)*.

![naoqi_driver2 Running](assets/ros2_naoqi_driver_1.png)

In another terminal on Pepper, list the active ROS 2 topics:
```bash
ssh nao@$PEPPER_IP
ros2 topic list
```

![ROS 2 Topic List](assets/ros2_naoqi_driver_2.png)

You will see topics for:
* `/naoqi_driver/camera/front/image_raw`
* `/naoqi_driver/imu/torso`
* `/naoqi_driver/joint_states`
* `/naoqi_driver/laser`
* `/naoqi_driver/sonar`
* `/cmd_vel`

---

## Step 9: Test Essential Aliases

The pre-configured environment provides fast aliases for common robot tasks:

```bash
# Make Pepper speak through the onboard speakers
say "Hello! I am now running ROS 2 Humble Hawksbill natively!"

# Stand up / Wake motors
wake

# Re-align posture (head, hip, knees straight)
straight

# Relax motors to resting posture
rest
```

---

## Step 10: Remote Visualization (PC RViz2)

On your development PC (with ROS 2 Humble installed and connected to the same Wi-Fi):

```bash
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=0  # Ensure matches Pepper's domain (default is 0)

# Verify you see the robot's topics on your PC
ros2 topic list

# Launch RViz2
rviz2
```

In RViz2, click **Add -> By topic** and select `/naoqi_driver/camera/front/image_raw` to view live camera feeds from Pepper, or add the TF display to monitor joint transforms in real time!

---

## Next Steps

* Learn how to monitor and control Pepper in **[[ROS 2 & naoqi_driver2 Usage|ROS-2-&-naoqi_driver2-Usage]]**.
* Discover embedded AI with Vosk speech recognition in **[[Embedded AI & Perception|Embedded-AI-&-Perception]]**.
* Explore system architecture and inner workings in **[[Architecture & Design|Architecture-&-Design]]**.
