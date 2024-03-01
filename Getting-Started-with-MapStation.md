# Getting Started with MapStation

This guide assumes you already have a MapStation project set up, otherwise, check out the [MapStation Docs](https://github.com/BRCMapStation/Docs/wiki) to learn how to set it up!

First, open your MapStation project in the Unity Editor and head to `Window -> Package Manager`.

Make sure your MapStation packages are up-to-date, 0.12.2 is the latest version at the time of writing:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/49e641b5-9101-424d-b0e5-aa88bbeba774)

## Git installation (Recommended)

If you don't have Git installed already, you can open a Powershell window then paste and run the following command:

```shell
winget install -e --id Git.Git
```

This will install Git from Winget.

Once that's done, click the Plus sign at the top left of the window then `Add package from git URL`

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/abde1c9a-7662-46bc-9265-d2a9e1cf9b1c)


![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/3c26ca0d-026a-4940-983c-7109375e17fc)

Paste the following text into the little input box that pops up:

```
https://github.com/LazyDuchess/BRC-LuaEngine.git?path=/LuaEngine.Editor/Packages/com.lazyduchess.luaengine#master
```

Click `Add` and the package should install successfully!

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/021caef6-0c45-4490-b31d-4f9e573a8270)

## Now what?

You now have a few new Lua-related components you can add to any GameObject in your map:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/f7949b2b-7001-4cec-b922-3abc73494d5f)

You can now attach Lua Behavior scripts to objects and give them values that can be read back or set from any Lua script:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/14bc0f3d-82d7-4114-af23-54866c9bd6ca)

