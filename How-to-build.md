# Requirements

### Windows

* Powershell 7 or later
* Cmake 3.12.1 or later
* Visual Studio 2017

### Linux

* Powershell
* Cmake 3.12.1 or later

### OSX

* Powershell
* Cmake 3.12.1 or later

# How to build

## NcnnDotNet.Native

````shell
$ cd src/NcnnDotNet.Native
$ pwsh Build.ps1 <Debug/Release> cpu 64 desktop
````

If you want to make enable vulkan, you set environmental value `VULKAN_SDK` before kick script.

````shell
$ set VULKAN_SDK=D:\Works\Lib\VulkanSDK\1.2.189.0
$ pwsh Build.ps1 <Debug/Release> vulkan 64 desktop
````

## NcnnDotNet

````shell
$ cd src/NcnnDotNet
$ dotnet build -c <Debug/Release>
````