This page guides you through the process of creating a custom build of the LiteFX engine, its samples and tests.

## Building under Windows

<!-- ... -->

## Building under Linux

> ⚠ Please note that Linux support is currently experimental and under active development. The compatible changes are pushed to the [linux branch](https://github.com/crud89/LiteFX/tree/linux).

Building under Linux only supports the Vulkan backend. Before attempting a build, there are some prerequisites that need to be installed:

```
sudo apt update && sudo apt upgrade
sudo apt install g++ gdb make cmake ninja-build zip pkg-config libxinerama-dev libxcursor-dev xorg-dev libglu1-mesa-dev
```

Additionally, the Vulkan SDK needs to be installed as described in [this guide](https://vulkan.lunarg.com/doc/view/latest/linux/getting_started.html). It is important to use the tarball version of the SDK.

Next, create a new directory and clone the repository into it:

```sh
mkdir ~/repos/litefx/
cd ~/repos/litefx/
git clone --recursive -b linux https://github.com/crud89/LiteFX.git .
```

Finally, you can build the source as usual:

```sh
cmake src/ --preset linux-x64-debug
cmake --build out/build/linux-x64-debug/
```