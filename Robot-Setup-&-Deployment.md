# Robot Setup & Deployment

This document provides a thorough walkthrough for configuring the robot's network, managing storage space, transferring the environment, and understanding the automatic initialization scripts.

---

## 1. Hardware Compatibility

| Robot Platform | NAOqi OS Version | Processor Architecture | Compatibility Status |
| :--- | :--- | :--- | :--- |
| **Pepper 2.5** (Standard/SSPL) | 2.5.5.5 / 2.5.10 | Intel Atom E3845 (x86 32-bit) | **Fully Supported & Verified** |
| **Pepper 1.8** | 2.5.x | Intel Atom E3845 (x86 32-bit) | **Fully Supported** |
| **NAO V6** | 2.8.x | Intel Atom E3845 (x86 64-bit) | Supported via 32-bit compatibility or direct build |
| **NAO V5** | 2.1.4 / 2.8 | Intel Atom Z530 (x86 32-bit) | Supported (Ensure minimum 8GB storage expansion) |

---

## 2. Network Configuration

### 2.1 Finding the Robot's IP
Press the robot's chest button once. Pepper or NAO will speak its currently assigned IP address (e.g., `192.168.1.150`).

On your workstation, store the IP in an environment variable:
```bash
export PEPPER_IP=192.168.1.150
```

### 2.2 Wi-Fi vs. Wired Ethernet
* **Wi-Fi (`wlan0`)**: Recommended for active navigation and autonomous tasks. Ensure the robot and your PC are on the same 5 GHz Wi-Fi network with client-to-client traffic enabled (disable AP client isolation).
* **Wired Ethernet (`eth0`)**: Highly recommended during the initial file transfer and heavy debugging. Connect an Ethernet cable directly to the RJ45 port under Pepper's neck hatch or behind NAO's head.

### 2.3 Setting Up Passwordless SSH
To eliminate password prompts during deployment and script execution:

```bash
# Generate key if you haven't already
[ -f ~/.ssh/id_rsa.pub ] || ssh-keygen -t rsa -b 4096

# Copy public key to Pepper (default password is 'nao')
ssh-copy-id nao@$PEPPER_IP
```

---

## 3. Pre-Installation Backup (Crucial Safety Step)

> [!IMPORTANT]
> **Backup First!** Always create and download a backup of your robot's existing applications, databases, and preferences **before executing any `rm` command or deploying new archives**.

1. Connect to the robot via SSH and create a local safety tarball of your system configurations:
   ```bash
   ssh nao@$ROBOT_IP
   cd /home/nao

   tar -cvf ~/robot_backup_before_ros2.tar \
       .local/share/PackageManager \
       .local/share/PreferenceManager \
       .config \
       naoqi \
       .bash_profile 2>/dev/null || true
   exit
   ```

2. From your development computer, download a copy of the backup:
   ```bash
   scp nao@$ROBOT_IP:~/robot_backup_before_ros2.tar ./
   ```

---

## 4. Storage Verification & Housekeeping

Now that your backup is safely saved on your computer, check the internal storage partition mounted at `/home`:

```bash
ssh nao@$ROBOT_IP "df -h /home"
```

Expected output:
```text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda3        25G  8.2G   16G  35% /home
```

### Freeing Up Space if Available Space < 8 GB
If your robot has less than 8 GB available, you can safely remove temporary logs, cached recordings, or crash dumps:

```bash
ssh nao@$ROBOT_IP

# Remove old logs and crash dumps
rm -rf /var/log/naoqi/*
rm -rf /home/nao/naoqi/logs/*
rm -rf /var/lib/minidump/*

# Remove old camera captures, audio recordings, and python cache
rm -rf /home/nao/recordings/*
rm -rf ~/.cache/*
```

> [!CAUTION]
> **Never run `rm -rf /home/nao/.local/share/PackageManager/apps/*`!**  
> Doing so permanently deletes your installed language packages (e.g., Spanish voices), dialog engines, and core robot behaviors.

---

## 5. Archive Transfer & Extraction

### Transferring the Archive
Use `rsync` or `scp`. `rsync` is preferred because it supports resuming if the Wi-Fi connection drops:

```bash
rsync -avP --inplace nao_os_jazzy.tar.lzma nao@$ROBOT_IP:/home/nao/
```

### Extracting Directly in `/home/nao`
Log in to the robot and extract:

> [!NOTE]
> The ROS 2 archive is cleanly partitioned: it only installs `gentoo/`, `ros2_jazzy/`, `catkin_ros2/`, `.bash_profile`, and `.local/share/scripts/`. It will **never** overwrite your robot's apps, languages, or system databases.

```bash
ssh nao@$ROBOT_IP

cd /home/nao

# Extract using -k (--keep-old-files) to guarantee existing robot files are never overwritten
tar -J -xvf ./nao_os_jazzy.tar.lzma -k 2>/dev/null || tar -J -xvf ./nao_os_jazzy.tar.lzma

# Delete archive immediately to reclaim space
rm ./nao_os_jazzy.tar.lzma
```

---

## 6. Shell Initialization & `.bash_profile`

When you log into the robot via SSH, `/home/nao/.bash_profile` automatically orchestrates the environment:

### What `.bash_profile` Does Under the Hood:

1. **Creates Symlink `/tmp/gentoo`**:
   ```bash
   if [ ! -L /tmp/gentoo ]; then
     ln -s /home/nao/gentoo /tmp/gentoo
   fi
   ```
2. **Auto-detects Network Interface & IP**:
   Detects whether `eth0` or `wlan0` is active and sets `ROS_IP` and `ROS_NETWORK_INTERFACE`:
   ```bash
   MACHINE_IP=$(ifconfig eth0 | grep 'inet ' | cut -d: -f3 | awk '{ print $2}')
   if [ -z "$MACHINE_IP" ]; then
       MACHINE_IP=$(ifconfig wlan0 | grep 'inet ' | cut -d: -f3 | awk '{ print $2}')
       MACHINE_INTERFACE="wlan0"
   else
       MACHINE_INTERFACE="eth0"
   fi
   export ROS_IP=$MACHINE_IP
   export ROS_NETWORK_INTERFACE=$MACHINE_INTERFACE
   ```
3. **Transitions into the Gentoo Prefix Shell**:
   Launches `/tmp/gentoo/bin/bash` with a clean environment (`env -i`) retaining essential variables:
   ```bash
   EPREFIX=/tmp/gentoo
   SHELL=/tmp/gentoo/bin/bash
   RETAIN="HOME=$HOME TERM=$TERM USER=$USER SHELL=$SHELL XDG_RUNTIME_DIR=$XDG_RUNTIME_DIR"
   env -i $RETAIN $SHELL -l
   ```
4. **Sources ROS 2 and Driver Workspaces**:
   ```bash
   . ~/ros2_humble/install/local_setup.bash
   . ~/catkin_ros2/install/local_setup.bash
   ```
5. **Resolves `libqi` Shared Library Precedence**:
   Ensures Python bindings load the correct `libqi.so` without symbol collisions:
   ```bash
   export LD_LIBRARY_PATH=/tmp/gentoo/usr/lib/python3.11/site-packages/qi:$LD_LIBRARY_PATH
   ```

---

## 6. Hardware Clock Synchronization (2014 Issue)

NAOqi robots frequently suffer from empty CMOS backup batteries. When disconnected from the internet, the hardware clock often reverts to **January 2014**.

### Why This Matters
* Outdated clocks cause SSL certificate validation failures when using `git`, `pip`, or `wget`.
* Timestamps on ROS 2 messages (`header.stamp`) will be out of sync with your remote development workstation, causing TF buffer lookups to fail!

### How to Fix

#### Method A: Sync with Development PC (Fastest)
Run this command from your computer to push your computer's current UTC time directly to Pepper:

```bash
ssh nao@$PEPPER_IP "date -s '$(date -u +'%Y-%m-%d %H:%M:%S')'"
```

#### Method B: NTP Sync (If robot has internet access)
```bash
ssh nao@$PEPPER_IP "ntpdate -u pool.ntp.org"
```

---

## 7. Verifying Deployment Health

Once logged in, verify each subsystem:

```bash
# 1. Check GCC Compiler
gcc --version

# 2. Check Python Version and Modules
python3 -c "import rclpy, qi, onnxruntime, tflite_runtime; print('All core modules imported successfully!')"

# 3. Check ROS 2 CLI
ros2 pkg list | grep naoqi

# 4. Check Robot Hardware Communication
qicli call ALMemory.getData "RobotConfig/Body/Model"
```

If all commands succeed without errors, your deployment is completely healthy and ready for active development!
