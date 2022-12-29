# Requirements

* docker
  * 19.0 or higher
* [CMake](https://cmake.org/)
  * 3.12.1 or higher
  * If you do not want to add CMake path to environment variable, you must type fullpath of CMake when build library.
* [.NET Core 3.1](https://www.microsoft.com/net/core)
* [PowerShell Core 6](https://github.com/PowerShell/PowerShell/releases)

# Preparations

````bash
$ git clone https://github.com/takuya-takeuchi/NcnnDotNet
$ cd NcnnDotNet
$ git submodule update --init --recursive
````

# How to build NcnnDotNet.Native

````bash
$ cd src/NcnnDotNet.Native
$ pwsh Build.ps1 <Debug/Release> cpu 64 desktop
````

If you want to make enable vulkan, you set environmental value `VULKAN_SDK` before kick script.

````shell
$ export VULKAN_SDK=~/VulkanSDK/1.2.189.0
$ pwsh Build.ps1 <Debug/Release> vulkan 64 desktop
````

# How to build NcnnDotNet

````bash
$ cd src/NcnnDotNet
$ dotnet build -c <Debug/Release>
````