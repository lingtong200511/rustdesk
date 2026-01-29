# RustDesk Client Deployment Tutorial

This guide provides detailed instructions on how to build and run the RustDesk **Client** on a VPS or a local machine.

> **Note**: If you are looking to host your own RustDesk **ID/Relay Server** (hbbs/hbbr), please refer to the [RustDesk Server repository](https://github.com/rustdesk/rustdesk-server). This repository (`rustdesk/rustdesk`) contains the source code for the client application (the remote desktop software itself).

## Option 1: Direct Installation on Ubuntu 24.04 (Noble Numbat)

These steps will guide you through building the RustDesk client from source on Ubuntu 24.04.

### 1. Update System and Install Prerequisites

First, ensure your system is up to date and install the necessary build tools and libraries.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y g++ gcc git curl wget nasm yasm cmake make ninja-build pkg-config libclang-dev
```

### 2. Install Development Dependencies

Install the required development libraries for the UI and media handling.

```bash
sudo apt install -y libgtk-3-dev libxcb-randr0-dev libxdo-dev libxfixes-dev libxcb-shape0-dev \
    libxcb-xfixes0-dev libasound2-dev libpulse-dev libgstreamer1.0-dev \
    libgstreamer-plugins-base1.0-dev libpam0g-dev
```

### 3. Install Rust

Install the Rust programming language using `rustup`.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source "$HOME/.cargo/env"
```

### 4. Install and Configure vcpkg

RustDesk uses `vcpkg` to manage some static dependencies. It is recommended to use the version pinned in the official documentation.

```bash
# Clone vcpkg (pinned version for stability)
git clone --branch 2023.04.15 --depth=1 https://github.com/microsoft/vcpkg

# Bootstrap vcpkg
cd vcpkg
./bootstrap-vcpkg.sh -disableMetrics

# Install required libraries
./vcpkg install --disable-metrics libvpx libyuv opus aom

# Set the VCPKG_ROOT environment variable (add this to your .bashrc to make it permanent)
export VCPKG_ROOT=$HOME/vcpkg
cd ..
```

### 5. Clone RustDesk Repository

```bash
git clone --recurse-submodules https://github.com/rustdesk/rustdesk
cd rustdesk
```

### 6. Download Sciter Dynamic Library

RustDesk uses Sciter for its UI (unless using the Flutter version). You need to download the shared library.

```bash
# Create the target directory
mkdir -p target/debug
mkdir -p target/release

# Download the library
wget https://raw.githubusercontent.com/c-smile/sciter-sdk/master/bin.lnx/x64/libsciter-gtk.so

# Move it to the target directories
cp libsciter-gtk.so target/debug/
cp libsciter-gtk.so target/release/
```

### 7. Build and Run

Now you can build and run the application.

**To run in debug mode:**
```bash
cargo run
```

**To build a release binary:**
```bash
cargo build --release
```
The optimized binary will be located at `target/release/rustdesk`.

---

## Option 2: Docker Deployment (Build Environment)

The `Dockerfile` provided in this repository is designed to create a consistent **build environment**. This is useful if you want to compile the binary without installing all dependencies on your host VPS.

### 1. Build the Builder Image

```bash
git clone https://github.com/rustdesk/rustdesk
cd rustdesk
git submodule update --init --recursive
docker build -t "rustdesk-builder" .
```

### 2. Compile RustDesk using the Container

Run the container to build the application. This mounts your current directory so the artifacts are saved to your host machine.

```bash
docker run --rm -it \
  -v $PWD:/home/user/rustdesk \
  -v rustdesk-git-cache:/home/user/.cargo/git \
  -v rustdesk-registry-cache:/home/user/.cargo/registry \
  -e PUID="$(id -u)" \
  -e PGID="$(id -g)" \
  rustdesk-builder
```

To build the **release** version (optimized):

```bash
docker run --rm -it \
  -v $PWD:/home/user/rustdesk \
  -v rustdesk-git-cache:/home/user/.cargo/git \
  -v rustdesk-registry-cache:/home/user/.cargo/registry \
  -e PUID="$(id -u)" \
  -e PGID="$(id -g)" \
  rustdesk-builder --release
```

### 3. Run the Binary

After the build completes, the binary will be available in `target/debug/rustdesk` or `target/release/rustdesk`.

You can run it on your host machine (provided you have the runtime dependencies like `libgtk-3-0`, `libsciter-gtk.so`, etc. installed):

```bash
# Ensure libsciter-gtk.so is in the same directory or library path
cp target/release/libsciter-gtk.so .
./target/release/rustdesk
```

> **Note**: Running the GUI client *inside* a Docker container is advanced and requires X11 forwarding (passing `$DISPLAY` and mounting `/tmp/.X11-unix`). The official Dockerfile is for building only.
