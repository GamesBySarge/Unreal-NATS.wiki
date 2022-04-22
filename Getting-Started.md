# Example Project (Windows)

To make it easier to get started with Unreal-NATS, this document will describe how to set up an example project in Unreal Engine which uses the plugin.

## Dependencies

Unreal Engine Source
* 4.27
* 5.0

CMake 3.21 or greater

Visual Studio 2019 or greater

See the Unreal Engine documentation on how to build Unreal Engine.

## Temporary Dependencies

In the near future I expect these dependencies to go away, but for now they're necessary.

Look in BUILDING.md in the source code for instructions.

## Create Project

Create the Unreal Project and add at least one C++ class if you haven't already.  Even if you already have a project, I highly recommend you start with a fresh project for experimenting.  You can always copy your code to your real project later.

## Download GBSNats source

If you're using `git`, the best way is to use a `git submodule`.

In a command prompt shell, from within your project folder where the `uproject` file exists do the following.

```bat
mkdir Plugins
cd Plugins
git submodule add https://github.com/GamesBySarge/Unreal-NATS.git GBSNats
cd GBSNats
git checkout 1-windows-build
git submodule update --init --recursive
```

## Build

From the Unreal Engine source folder, run the following.

```bat
Engine\Build\BatchFiles\Build.bat <project> Win64 Development <project_folder>\<project>.uproject
Engine\Build\BatchFiles\Build.bat <project>Editor Win64 Development <project_folder>\<project>.uproject
```

## Temporary Dependencies

Copy these files to `<projet_folder>\Plugins\GBSNats\Binaries\Win64`

```
<vcpkg_folder>\installed\x64-windows\bin\libcrypto-1_1-x64.dll
<vcpkg_folder>\installed\x64-windows\bin\libssl-1_1-x64.dll
<project_folder>\Plugins\GBSNats\ThirdParty\nats\Binaries\lib\nats.dll
<project_folder>\Plugins\GBSNats\ThirdParty\nats\Binaries\bin\protobuf-c.dll
```




