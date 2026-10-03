# Troubleshooting & FAQ

This guide contains solutions for common issues, error messages, and frequently asked questions encountered while working with **ros2_4_naoOS**.

---

## 1. Troubleshooting Common Issues

### 1.1 Git SSL Certificate Verification Error
* **Error**:
  ```text
  fatal: unable to access 'https://github.com/...': server certificate verification failed. CAfile: none CRLfile: none
  ```
* **Cause**: Pepper's onboard real-time clock (RTC) has reset back to **January 2014**. Modern SSL certificates appear expired or not yet valid.
* **Fix**:
  1. Synchronize the robot's date with your computer's current time:
     ```bash
     ssh nao@$PEPPER_IP "date -s '$(date -u +'%Y-%m-%d %H:%M:%S')'"
     ```
  2. For git specifically, you can also disable verification:
     ```bash
     git config --global http.sslVerify false
     ```

---

### 1.2 Remote PC Cannot See Robot Topics (`ros2 topic list` is Empty)
* **Error**: `ros2 topic list` on the robot displays topics, but running `ros2 topic list` on your workstation returns only `/parameter_events` and `/rosout`.
* **Cause**: Your local Wi-Fi router has **multicast filtering** or **AP Client Isolation** enabled. DDS multicast discovery packets cannot cross between devices.
* **Fix**:
  1. Verify both machines share the identical `ROS_DOMAIN_ID`:
     ```bash
     echo $ROS_DOMAIN_ID  # Should be identical on both robot and PC (default is 0)
     ```
  2. Switch to **FastDDS Unicast Mode** as documented in the [[ROS 2 & naoqi_driver2 Usage|ROS-2-&-naoqi_driver2-Usage#5-working-across-restricted-networks-fastdds-setup]] guide.

---

### 1.3 `libqi.so` Collision & Undefined Symbol Fault
* **Error**:
  ```text
  ImportError: .../libqi.so: undefined symbol: _ZN2qi12Session...
  ```
* **Cause**: A symbol collision between Aldebaran's `libqi-release` (compiled for the ROS 2 C++ packages) and `libqi-python` (used by Python 3.11 scripts).
* **Fix**:
  Verify your `.bash_profile` contains the following line at the bottom:
  ```bash
  export LD_LIBRARY_PATH=/tmp/gentoo/usr/lib/python3.11/site-packages/qi:$LD_LIBRARY_PATH
  ```
  This ensures Python's bindings resolve against the correct dynamic library first.

---

### 1.4 Crash with `Illegal instruction (core dumped)`
* **Error**:
  ```text
  Illegal instruction (core dumped)
  ```
* **Cause**: A binary was compiled with AVX, AVX2, or FMA vector extensions. Pepper's **Intel Atom CPU** only supports up to **SSE4.2**.
* **Fix**:
  * Never install standard pre-built wheels for TensorFlow or ONNX from PyPI via `pip install tensorflow` (they require AVX).
  * Use the custom pre-compiled wheels provided in `ros2_4_naoOS/wheels/` (built for `linux_i686` without AVX).
  * When compiling C++ code, pass `-msse -msse2 -msse3 -msse4.1 -mfpmath=sse` and avoid `-march=native` if building on an AVX-enabled host.

---

### 1.5 `No space left on device` during Installation
* **Error**: `tar: write error: No space left on device`
* **Cause**: The robot's `/home` partition has less than 8 GB of free space.
* **Fix**:
  1. **Backup First**: Before deleting anything, make a safety backup of your robot configs:
     ```bash
     cd /home/nao && tar -cvf ~/robot_backup.tar .local/share/PackageManager .local/share/PreferenceManager .config naoqi 2>/dev/null || true
     ```
  2. Check free space: `df -h /home`
  3. Safely remove old logs, crash dumps, and recordings (**never delete `PackageManager/apps`!**):
     ```bash
     rm -rf /var/log/naoqi/*
     rm -rf /home/nao/naoqi/logs/*
     rm -rf /var/lib/minidump/*
     rm -rf /home/nao/recordings/*
     rm -rf ~/.cache/*
     ```
  4. Clean python caches:
     ```bash
     find /home/nao/gentoo -name "__pycache__" -exec rm -rf {} + 2>/dev/null || true
     ```

---

### 1.6 `mimick_vendor` Build Failure on 32-bit Architecture
* **Error**: During `colcon build`, `mimick_vendor` halts with architecture detection errors.
* **Cause**: `mimick_vendor` upstream CMake does not automatically recognize 32-bit x86.
* **Fix**:
  Patch the CMakeLists file before resuming colcon:
  ```bash
  sed -i '61s/.*/  set (_ARCH "x86")/' ~/ros2_humble/build/mimick_vendor/mimick-*/CMakeLists.txt
  colcon build --symlink-install
  ```

---

### 1.7 Softlink `/tmp/gentoo` Missing After Reboot
* **Error**: `bash: /tmp/gentoo/bin/bash: No such file or directory`
* **Cause**: NAOqi OS clears `/tmp` on system reboot.
* **Fix**:
  The included `.bash_profile` recreates this link automatically upon login:
  ```bash
  if [ ! -L /tmp/gentoo ]; then
    ln -s /home/nao/gentoo /tmp/gentoo
  fi
  ```
  If you bypassed `.bash_profile`, run `ln -s /home/nao/gentoo /tmp/gentoo` manually.

---

## 2. Frequently Asked Questions (FAQ)

### Q: Does this overwrite or break standard NAOqi / Choregraphe?
**A:** No. Gentoo Prefix is strictly contained inside `/home/nao/gentoo` and `/tmp/gentoo`. The host `/` filesystem and factory `naoqi-bin` daemon are unmodified. You can continue using Choregraphe or Aldebaran Python 2.7 APIs alongside ROS 2.

---

### Q: Can I install additional Python packages?
**A:** Yes. Once inside the prefix shell, standard `pip install <package_name>` works. Note that any packages containing C-extensions must be compilable on 32-bit x86 without AVX.

---

### Q: How do I completely uninstall ros2_4_naoOS?
**A:** Simply delete the directories from Pepper:
```bash
ssh nao@$PEPPER_IP
rm -rf /home/nao/gentoo /home/nao/ros2_humble /home/nao/catkin_ros2 /tmp/gentoo
```
Then restore your original `~/.bash_profile`. The robot is now 100% back to factory state.

---

### Q: Can I run RViz2 directly on the robot?
**A:** No. Pepper is a headless robot without a GPU or display server. RViz2 has been deliberately excluded to conserve space. Run RViz2 on your laptop or workstation and connect over ROS 2 DDS.

---

### Q: Does this work on the NAO robot as well?
**A:** Yes! NAO V5 and V6 share the same architecture family. For NAO V5, verify that your `/home` partition or external USB storage has at least 8 GB available.
