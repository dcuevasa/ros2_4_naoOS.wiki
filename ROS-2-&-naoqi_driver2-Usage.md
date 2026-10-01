# ROS 2 & naoqi_driver2 Usage

This guide covers running **naoqi_driver2**, interacting with the robot through ROS 2 topics and services, driving the mobile base, and configuring remote visualization on an external workstation.

---

## 1. Starting the Driver

To interface ROS 2 with Pepper's physical hardware (motors, joint encoders, cameras, sonars, lasers, and IMU), start the driver node:

### Method 1: The Quick Alias (Recommended)
On Pepper:
```bash
nao_driver
```
*This alias automatically reads Pepper's active IP address and network interface (`eth0` or `wlan0`), then launches the driver.*

### Method 2: Manual ROS 2 Launch
```bash
ros2 launch naoqi_driver naoqi_driver.launch.py \
  nao_ip:=$ROS_IP \
  network_interface:=$ROS_NETWORK_INTERFACE
```

You can pass additional launch parameters:
* `namespace:=/pepper` — Prefix all topics with a namespace.
* `use_sim_time:=false` — Use real hardware timestamps.

---

## 2. Topic Reference

Once the driver is active, `ros2 topic list` reveals the full array of robot sensors and actuators:

![Topic List](assets/ros2_naoqi_driver_2.png)

### Published Sensor Topics

| Topic Name | Message Type | Rate (approx.) | Description |
| :--- | :--- | :--- | :--- |
| `/naoqi_driver/joint_states` | `sensor_msgs/msg/JointState` | 50 Hz | Current angles, velocities, and currents for all 20+ joints |
| `/naoqi_driver/camera/front/image_raw` | `sensor_msgs/msg/Image` | 15–30 Hz | Front RGB camera stream |
| `/naoqi_driver/camera/front/camera_info`| `sensor_msgs/msg/CameraInfo` | 15–30 Hz | Intrinsic calibration parameters for front camera |
| `/naoqi_driver/camera/bottom/image_raw`| `sensor_msgs/msg/Image` | 15–30 Hz | Lower RGB camera stream |
| `/naoqi_driver/laser` | `sensor_msgs/msg/LaserScan` | 10 Hz | Combined base laser rangefinder data |
| `/naoqi_driver/sonar` | `sensor_msgs/msg/Range` | 10 Hz | Front and rear ultrasonic obstacle distance |
| `/naoqi_driver/imu/torso` | `sensor_msgs/msg/Imu` | 50 Hz | 3-axis gyro and accelerometer from torso IMU |
| `/naoqi_driver/battery` | `sensor_msgs/msg/BatteryState`| 1 Hz | Battery percentage, voltage, and charging status |
| `/tf` & `/tf_static` | `tf2_msgs/msg/TFMessage` | Dynamic | Complete robot kinematic coordinate frames |

### Subscribed Actuation Topics

| Topic Name | Message Type | Description |
| :--- | :--- | :--- |
| `/cmd_vel` | `geometry_msgs/msg/Twist` | Velocity command for Pepper's holonomic omnidirectional base |
| `/joint_angles` | `naoqi_bridge_msgs/msg/JointAnglesWithSpeed` | Direct angular target positions with target speed fraction |

---

## 3. Controlling the Robot

### 3.1 Mobile Base Teleoperation
Pepper features an omnidirectional base capable of simultaneous forward/backward, lateral strafe, and rotational motion.

#### Drive Forward:
```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.2, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.0}}"
```

#### Rotate Counter-Clockwise:
```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist \
  "{linear: {x: 0.0, y: 0.0, z: 0.0}, angular: {x: 0.0, y: 0.0, z: 0.5}}"
```

#### Emergency Stop:
```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{}"
```

### 3.2 Teleop via Keyboard (Remote PC)
On your development PC connected to the same ROS 2 network:
```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```
Use the standard keys (`i`, `j`, `k`, `l`, `m`, `,`) to smoothly steer Pepper.

---

## 4. Remote PC Workstation Setup

Running RViz2 and complex navigation algorithms onboard Pepper's Atom CPU is not advised. Instead, connect your development computer over the network.

### 4.1 Prerequisites on the PC
* Ubuntu 22.04 with **ROS 2 Humble** installed.
* Robot and PC connected to the same local Wi-Fi / Ethernet subnet.

### 4.2 Network Environment Configuration
On your development workstation:

```bash
# Source ROS 2
source /opt/ros/humble/setup.bash

# Match domain ID (default is 0)
export ROS_DOMAIN_ID=0

# Verify connectivity
ros2 node list
```

You should see `/naoqi_driver` listed immediately.

> [!WARNING]
> If `ros2 topic list` works on the robot but returns empty on your PC, multicast discovery is being blocked by your Wi-Fi router. See the **FastDDS Discovery** section below.

### 4.3 Visualizing Sensors in RViz2
Launch RViz2 on your PC:
```bash
rviz2
```

In the RViz2 window:
1. Set **Fixed Frame** to `base_footprint` or `odom`.
2. Click **Add -> By topic**:
   * Select `/naoqi_driver/camera/front/image_raw` to see Pepper's live camera feed.
   * Select `/naoqi_driver/laser` to visualize laser scan points around the base.
   * Select `/tf` to observe the coordinate frames moving as joints actuate.

---

## 5. Working Across Restricted Networks (FastDDS Setup)

On corporate, university, or conference Wi-Fi networks where UDP Multicast is disabled, standard ROS 2 discovery will fail. You can resolve this using FastDDS unicast configuration.

Create a `fastdds_unicast.xml` file on both the robot and your workstation:

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<profiles xmlns="http://www.eprosima.com/XMLSchemas/fastRTPS_Profiles">
    <transport_descriptors>
        <transport_descriptor>
            <transport_id>CustomUDPTransport</transport_id>
            <type>UDPv4</type>
        </transport_descriptor>
    </transport_descriptors>
    <participant profile_name="unicast_profile" is_default_profile="true">
        <rtps>
            <userTransports>
                <transport_id>CustomUDPTransport</transport_id>
            </userTransports>
            <builtin>
                <initialPeersList>
                    <!-- Add Pepper IP -->
                    <locator>
                        <udpv4>
                            <address>192.168.1.150</address>
                        </udpv4>
                    </locator>
                    <!-- Add PC IP -->
                    <locator>
                        <udpv4>
                            <address>192.168.1.50</address>
                        </udpv4>
                    </locator>
                </initialPeersList>
            </builtin>
        </rtps>
    </participant>
</profiles>
```

Activate it in your terminal:
```bash
export FASTRTPS_DEFAULT_PROFILES_FILE=/path/to/fastdds_unicast.xml
```
Now, ROS 2 discovery will route directly over point-to-point unicast UDP.
