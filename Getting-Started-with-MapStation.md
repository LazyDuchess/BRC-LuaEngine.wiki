# Getting Started with MapStation

This guide assumes you already have a MapStation project set up, otherwise, check out the [MapStation Docs](https://github.com/BRCMapStation/Docs/wiki) to learn how to set it up!

First, open your MapStation project in the Unity Editor and head to `Window -> Package Manager`.

Make sure your MapStation packages are up-to-date, 0.12.2 is the latest version at the time of writing:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/49e641b5-9101-424d-b0e5-aa88bbeba774)

Now, choose if you want to install the LuaEngine package from Git (Online) or offline:

## Git installation (Recommended)

If you don't have Git installed already, you can open a Powershell window then paste and run the following command:

```shell
winget install -e --id Git.Git
```

This will install Git from Winget.

Once that's done, click the Plus sign at the top left of the Package Manager window then `Add package from git URL`

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/abde1c9a-7662-46bc-9265-d2a9e1cf9b1c)


![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/3c26ca0d-026a-4940-983c-7109375e17fc)

Paste the following text into the little input box that pops up:

```
https://github.com/LazyDuchess/BRC-LuaEngine.git?path=/LuaEngine.Editor/Packages/com.lazyduchess.luaengine#master
```

Click `Add` and the package should install successfully!

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/021caef6-0c45-4490-b31d-4f9e573a8270)

***

## Offline Installation

Head to the Releases section of this repository and downloaded the latest `com.lazyduchess.luaengine.zip` file:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/698ac0bb-7284-4ca0-921a-b16a9f555936)

Extract this zip file somewhere you can find it later, in its own folder.

Click the Plus sign at the top left of the Package Manager window then `Add package from disk`

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/abde1c9a-7662-46bc-9265-d2a9e1cf9b1c)

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/3b68e649-293b-40e6-aa98-a41cab377e79)

In this new window, navigate to the `package.json` file you extracted previously from the `com.lazyduchess.luaengine.zip` and click Open.

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/3fde3789-5431-4b25-96a4-0090f11e579f)

The package should now install!

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/ef3fb446-eb17-40e5-9668-4ea8fb439d4b)

***

## The packages are done installing, now what?

You now have a few new Lua-related components you can add to any GameObject in your map:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/f7949b2b-7001-4cec-b922-3abc73494d5f)

You can now attach Lua Behavior scripts to objects and give them values that can be read or set from any Lua script:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/14bc0f3d-82d7-4114-af23-54866c9bd6ca)

## Shipping Lua Scripts with custom maps

### Support for packaging Lua scripts and Maps together is still a work in progress!

For Lua scripts bundled with custom maps, you should put your scripts in a `lua.luamod` file inside your Map folder in your MapStation project, like so:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/11884ff4-b38d-49ea-99ff-32fb6a2ad68c)

This will make it so that when you build a Thunderstore package via `BRC MapStation -> Package for Thunderstore` the resulting package will automatically bundle your Lua scripts and add a dependency to the LuaEngine mod.

However, when building maps locally for testing purposes the `lua.luamod` file has to be manually copied into your `BepInEx/plugins` folder for the scripts to work in-game, as this process does not copy the Lua scripts to the game. You can put it in any subdirectory. Remember to update this file everytime you edit your scripts.

Lua scripts do not yet reload alongside the Map, so you do have to restart the game to see your changes.

## Further reading

Check out the [MapStation: Creating a Hurt Trigger](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/MapStation:-Creating-a-Hurt-Trigger) to learn how to create a custom behavior and attach it to a GameObject in your map.