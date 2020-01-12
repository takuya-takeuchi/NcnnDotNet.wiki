# Requirements

* [CMake](https://cmake.org/)
  * 3.0 or higher
  * If you do not want to add CMake path to environment variable, you must type fullpath of CMake when build library.
* [.NET Core 3.1](https://www.microsoft.com/net/core)
* [PowerShell Core 6](https://github.com/PowerShell/PowerShell/releases)
* Vulakn SDK
  * Optional

# Preparations

````bash
$ git clone https://github.com/takuya-takeuchi/NcnnDotNet
$ cd NcnnDotNet
$ git submodule update --init --recursive
````

## Install X11
* Please refer [About X11 for Mac](https://support.apple.com/en-us/HT201341)

## Install Vulkan SDK (Optional)

````bash
$ wget https://sdk.lunarg.com/sdk/download/1.1.92.1/mac/vulkansdk-macos-1.1.92.1.tar.gz?Human=true -O vulkansdk-macos-1.1.92.1.tar.gz
$ tar -xf vulkansdk-macos-1.1.92.1.tar.gz
$ export VULKAN_SDK=`pwd`/vulkansdk-macos-1.1.92.1/macOS
````

#### :bulb: NOTE

You need to launch XQuarts when use GUI functions of NcnnDotNet

# How to build NcnnDotNet.Native

````bash
$ cd NcnnDotNet/nuget
$ pwsh BuildOSX.ps1
````

# How to build NcnnDotNet

````bash
$ cd NcnnDotNet/src/NcnnDotNet
$ dotnet build -c Release
````