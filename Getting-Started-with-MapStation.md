# Getting Started with MapStation

This guide assumes you already have a MapStation project set up, otherwise, check out the [MapStation Docs](https://github.com/BRCMapStation/Docs/wiki) to learn how to set it up!

It's recommended you also read the [Script Types](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Script-Types) guide to understand what the differences are between `autorun` and `behavior` scripts.

First, open your MapStation project in the Unity Editor and head to `Window -> Package Manager`.

Make sure your MapStation packages are up-to-date, 0.13.0 is the latest version at the time of writing:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/2ca571f9-4cda-4fbb-8b50-68c258ddef6c)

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

Head to the Releases section of this repository and download the `com.lazyduchess.luaengine.zip` file from the latest Release:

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

For Lua scripts bundled with custom maps, you should put your scripts in a `lua` subdirectory inside of your Map directory in your MapStation project, following the normal `lua/autorun` and `lua/behavior` structure, like so:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/65f892fc-3368-4a68-a7fb-fff48225d146)

Whenever you build a custom map, the Lua scripts contained within this folder will be bundled into the resulting `.brcmap` file, allowing you to share maps with custom Lua scripts.

Building Thunderstore packages via `BRC MapStation -> Package for Thunderstore` will also automatically add a dependency to LuaEngine.

Lua scripts do not yet reload alongside the Map, so you do have to restart the game to see your changes.

## Further reading

Check out the [MapStation: Creating a Hurt Trigger](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/MapStation:-Creating-a-Hurt-Trigger) page to learn how to create a custom behavior and attach it to a GameObject in your map.