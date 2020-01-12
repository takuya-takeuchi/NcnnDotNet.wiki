# Requirements

* [CMake](https://cmake.org/)
  * 3.0 or higher
  * If you do not want to add CMake path to environment variable, you must type fullpath of CMake when build library.
* Visual Studio
  * Recommended 2017
* [.NET Core 3.1](https://www.microsoft.com/net/core)
* [PowerShell Core 6](https://github.com/PowerShell/PowerShell/releases)
* Vulakn SDK
  * Optional

# Preparations

````cmd
$ git clone https://github.com/takuya-takeuchi/NcnnDotNet
$ cd NcnnDotNet
$ git submodule update --init --recursive
````

# How to build NcnnDotNet.Native

````cmd
$ cd NcnnDotNet\nuget
$ pwsh BuildWindows.ps1
````

# How to build NcnnDotNet

````cmd
$ cd NcnnDotNet\src\NcnnDotNet
$ dotnet build -c Release
````