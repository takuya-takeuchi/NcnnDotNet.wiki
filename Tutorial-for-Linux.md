# Requirements

* docker
  * 19.0 or higher
* [.NET Core 3.1](https://www.microsoft.com/net/core)
* [PowerShell Core 6](https://github.com/PowerShell/PowerShell/releases)

# Preparations

````bash
$ git clone https://github.com/takuya-takeuchi/NcnnDotNet
$ cd NcnnDotNet
$ git submodule update --init --recursive
````

# How to build NcnnDotNet.Native

## build docker image to development

````bash
$ cd NcnnDotNet/docker
$ pwsh build_devel.ps1
````

## for Ubuntu Package

````bash
$ cd NcnnDotNet/nuget
$ pwsh BuildUbuntu16.ps1
````

## for CentOS Package

````bash
$ cd NcnnDotNet/nuget
$ pwsh BuildCentOS7.ps1
````

# How to build NcnnDotNet

````bash
$ cd NcnnDotNet/src/NcnnDotNet
$ dotnet build -c Release
````
