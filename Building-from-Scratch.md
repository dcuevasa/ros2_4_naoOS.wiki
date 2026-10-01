# Building from Scratch

This guide details the complete process of compiling **ros2_4_naoOS** from source using the multi-stage Docker build pipeline.

Building from scratch is useful if you want to:
* Upgrade ROS 2 packages or add custom C++ nodes into the sysroot.
* Update Python dependencies or compile a newer version of Vosk / Kaldi / ONNX Runtime.
* Target a different NAOqi version or compile custom ebuilds.

---

## 1. Build Pipeline Overview

The complete build pipeline consists of three sequential stages:

```mermaid
flowchart TD
    subgraph Stage1["Stage 1: Bootstrap Gentoo Prefix 32-bit"]
        DF1["Dockerfile.prefix\n(Base: 32bit/ubuntu:16.04)"]
        BS["bootstrap-prefix.sh\n(Stage 1 -> 2 -> 3 -> Final)"]
        DF1 --> BS
        BS --> Out1["gentoo_on_tmp.tar.lzma\n(~500 MB)"]
    end

    subgraph Stage2["Stage 2: Toolchain, Boost & Base Libraries"]
        DF2["Dockerfile.base_build\n(Base: 32bit/ubuntu:16.04)"]
        Out1 --> DF2
        Ebuilds["Custom Boost 1.78 ebuilds\nGCC 11.4 • Python 3.11 • OpenCV • Asio"]
        DF2 --> Ebuilds
        Ebuilds --> Out2["gentoo_prefix_base.tar.lzma\n(~1.2 GB)"]
    end

    subgraph Stage3["Stage 3: ROS 2 Humble, Driver & Embedded AI"]
        DF3["Dockerfile\n(Base: awesomebytes/pepper_2.5.5.5)"]
        Out2 --> DF3
        ROS["ROS 2 Humble Source Build\nnaoqi_driver2 • libqi 3.0\nVosk • Kaldi • ONNX • TFLite • spaCy"]
        DF3 --> ROS
        Compress["Parallel LZMA Compression (pxz)"]
        ROS --> Compress
        Compress --> Final["pepper_os.tar.lzma\n(~2.1 GB)"]
    end
```

---

## 2. Host Machine Requirements

* **Operating System**: Linux (Ubuntu 20.04/22.04/24.04 or Debian recommended).
* **Architecture**: x86_64 (runs 32-bit x86 Docker images natively without emulation overhead).
* **CPU**: 8+ cores recommended (compiling GCC, Kaldi, and ROS 2 takes significant time).
* **RAM**: 16 GB minimum (32 GB recommended to avoid out-of-memory during parallel builds).
* **Disk Space**: At least **60 GB free space** on the host Docker storage partition.

---

## 3. Stage 1: Bootstrapping Gentoo Prefix 32-bit

The first stage compiles a minimal, self-contained 32-bit Gentoo Prefix sysroot directly inside `/tmp/gentoo`.

1. Navigate to the `gentoo_prefix_32b/` directory:
   ```bash
   cd ros2_4_naoOS/gentoo_prefix_32b
   ```

2. Build the Docker image:
   ```bash
   docker build --progress plain -f Dockerfile.prefix -t gentoo_prefix_32b .
   ```
   *This downloads `bootstrap-prefix.sh` and builds the Gentoo Prefix through stages 1, 2, 3, and finalization.*

3. Export the compressed prefix archive:
   ```bash
   docker run --entrypoint /tmp/gentoo/executeonprefix gentoo_prefix_32b \
     "tar -c --lzma -f - -C /tmp gentoo" > ../gentoo_on_tmp.tar.lzma
   ```

4. Return to the root of the project:
   ```bash
   cd ..
   ```

---

## 4. Stage 2: Compiling Toolchain & Base Dependencies

This stage consumes `gentoo_on_tmp.tar.lzma` and builds the modern compilation toolchain and core libraries.

1. Ensure `gentoo_on_tmp.tar.lzma` is located in the `ros2_4_naoOS/` root directory.

2. Build the base Docker image:
   ```bash
   docker build --progress plain -f Dockerfile.base_build -t gentoo_prefix_base .
   ```

### Key Operations Performed in Stage 2:
* **Portage Git Sync**: Configures Portage to sync via GitHub mirror for fast package fetching.
* **GCC 11.4 Upgrade**: Installs `sys-devel/gcc-11.4.1` and selects it with `gcc-config 1`.
* **Python 3.11 Setup**: Configures Python 3.11 as the primary interpreter with pip and build tools.
* **Boost 1.78 Installation**: Applies custom ebuilds from `ebuilds/dev-libs/boost` and `ebuilds/dev-util/boost-build` required by `libqi` and ROS 2.
* **Asio 1.28.0**: Downloads and compiles Asio standalone library with `./configure && make install`.
* **OpenCV 4.7.0**: Clones `opencv` and `opencv_contrib` and compiles from source against Python 3.11 headers.
* **PCL & LAPACK**: Installs Point Cloud Library and OpenMP acceleration.

3. Export the base prefix archive:
   ```bash
   docker run --entrypoint /tmp/gentoo/executeonprefix gentoo_prefix_base \
     "tar -c --lzma -f - -C /tmp gentoo" > ./gentoo_prefix_base.tar.lzma
   ```

---

## 5. Stage 3: Compiling ROS 2 Humble & Embedded AI

This stage builds ROS 2 Humble, `naoqi_driver2`, Vosk/Kaldi, and ML runtimes directly inside an emulated Pepper 2.5 environment (`awesomebytes/pepper_2.5.5.5`).

1. Ensure `gentoo_prefix_base.tar.lzma` is present in `ros2_4_naoOS/`.

2. Build the final image:
   ```bash
   docker build --progress plain -t pepper_os_humble:latest .
   ```

### Critical Build Customizations in Stage 3:

#### A. 32-bit Package Trimming
To conserve space and avoid 32-bit architectural incompatibilities, unneeded packages are removed from `ros2.repos`:
```bash
rm -rf src/eclipse-cyclonedds \
       src/eclipse-iceoryx \
       src/ros-visualization \
       src/ros2/rviz \
       src/ros/ros_tutorials/turtlesim \
       src/ros2/geometry2/tf2_bullet \
       src/ros2/geometry2/test_tf2
```

#### B. The `mimick_vendor` 32-bit Patch
`mimick_vendor` fails on 32-bit x86 by default. It is patched automatically:
```bash
sed -i '61s/.*/  set (_ARCH "x86")/' \
  ~/ros2_humble/build/mimick_vendor/mimick-*/CMakeLists.txt
```

#### C. Intel Atom Optimizations for Kaldi & OpenBLAS
Kaldi speech recognition is built with OpenBLAS optimized for Atom CPUs:
```bash
make -C OpenBLAS OPENBLAS_TARGET=ATOM TARGET=ATOM ONLY_CBLAS=1 DYNAMIC_ARCH=1 USE_LOCKING=1 USE_THREAD=0 all
```

#### D. Aggressive Space Cleanup
Before creating the final archive, build artifacts, `.git` histories, and caches are stripped to save ~10 GB:
```bash
rm -rf /tmp/gentoo/var/cache/binpkgs/* /tmp/gentoo/var/tmp/* /home/nao/.cache/*
find . -type d -name "__pycache__" -exec rm -rf {} +
```

---

## 6. Extracting the Final Deployment Archive

The Dockerfile uses `pxz` (parallel LZMA compressor) to compress `/home/nao` into `/data/home/nao/pepper_os.tar.lzma`.

To copy the resulting archive onto your host machine:

```bash
# Start a container in the background
CONTAINER_ID=$(docker create pepper_os_humble:latest)

# Copy the compressed archive out to your local filesystem
docker cp ${CONTAINER_ID}:/data/home/nao/pepper_os.tar.lzma ./pepper_os.tar.lzma

# Remove the temporary container
docker rm ${CONTAINER_ID}
```

The resulting `pepper_os.tar.lzma` (~2.1 GB) is ready for direct deployment to Pepper or NAO!
