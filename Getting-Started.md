# Example Project (Windows)

To make it easier to get started with Unreal-NATS, this document will describe how to set up an example project in Unreal Engine which uses the plugin.

## Create Project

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
Engine\Build\BatchFiles\Build.bat <project> Win64 Debug <project_folder>\<project>.uproject
Engine\Build\BatchFiles\Build.bat <project>Editor Win64 Debug <project_folder>\<project>.uproject
```

