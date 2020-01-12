# Requirements

* docker
  * 19.0 or higher
* [.NET Core 3.1](https://www.microsoft.com/net/core)
* [PowerShell Core 6](https://github.com/PowerShell/PowerShell/releases)

# Preparations

````
git clone https://github.com/takuya-takeuchi/NcnnDotNet
cd NcnnDotNet
git submodule update --init --recursive
````

# How to build NcnnDotNet.Native

## for Ubuntu Package

````
cd NcnnDotNet/nuget
pwsh BuildUbuntu16.ps1
````

## for CentOS Package

````
cd NcnnDotNet/nuget
pwsh BuildCentOS7.ps1
````

# How to build NcnnDotNet

````
cd NcnnDotNet/src/NcnnDotNet
dotnet build -c Release
````
