# Script Types
There are different types of Lua Scripts, depending on what directory they're placed at.

## Autorun Scripts
Autorun scripts are located at `(Plugin folder)/lua/autorun` and any subdirectories.

These scripts run as soon as possible, when the game starts.

You can change the execution order of scripts by inserting the `--PRIORITY: (number)` comment anywhere inside of an Autorun script, with lower numbers running first. LuaEngine Autorun scripts have a priority of -100 to make them run first.

## Behavior Scripts
Behavior scripts are located at `(Plugin folder)/lua/behavior` and any subdirectories.

These scripts run on initialization in [LuaScriptBehavior](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptBehavior) components that point to them.

A local variable named `script` is passed to Behavior scripts, holding a reference to the associated [LuaScriptBehavior](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptBehavior) component.