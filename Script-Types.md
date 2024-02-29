# Script Types
There are different types of Lua Scripts, depending on what directory they're placed at.

## Autorun Scripts
Autorun scripts are located at `(Plugin folder)/lua/autorun` and any subdirectories.

These scripts run as soon as possible, when the game starts.

You can change the execution order of scripts by inserting the `--PRIORITY: (number)` comment anywhere inside of an Autorun script, with lower numbers running first. LuaEngine Autorun scripts have a priority of -100 to make them run first.

### Example
The following Autorun script forces the player into a BMX as soon as they load into any stage.
```lua
local function OnStagePostInitialization()
	-- Grab the current player.
	local player = WorldHandler.CurrentPlayer
	-- Force them into BMX.
	player.SetCurrentMoveStyleEquipped(MoveStyles.BMX)
	player.SwitchToEquippedMoveStyle(true, false, false)
end

-- Register our OnStagePostInitialization function to run when the game is done loading into a stage.
StageManager.OnStagePostInitialization.Add(OnStagePostInitialization)
```

## Behavior Scripts
Behavior scripts are located at `(Plugin folder)/lua/behavior` and any subdirectories.

Behavior scripts **MUST** have unique filenames, as [LuaScriptBehavior](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptBehavior) components refer to them by their filename. A good way to achieve this is by prefixing your script names with your username and/or plugin name, e.g. `lazyduchess.luaengine.Billboard.lua`

These scripts run on initialization in [LuaScriptBehavior](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptBehavior) components that point to them.

A local variable named `script` is passed to Behavior scripts, holding a reference to the associated [LuaScriptBehavior](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptBehavior) component.

### Example
The following Behavior script turns any object that it's attached to into a billboard that always faces the camera.
```lua
-- Store the GameObject we're attached to in a variable.
local gameObject = script.GameObject

-- Store our OnUpdate callback so that we can remove it if our component is destroyed.
local onUpdateCallback = nil

local function OnUpdate()
	-- The script is disabled - don't do anything.
	if not script.IsActiveAndEnabled then return end
	
	-- Get the game camera and copy its rotation.
	local camera = WorldHandler.CurrentCamera
	gameObject.SetEulerAngles(camera.GetEulerAngles())
end

local function OnDestroy()
	-- We've been destroyed - remove our OnUpdate callback.
	Core.OnUpdate.Remove(onUpdateCallback)
end

-- Register our OnUpdate function to run every frame.
onUpdateCallback = Core.OnUpdate.Add(OnUpdate)

-- Register our OnDestroy function to run when the script is destroyed.
script.OnDestroy.Add(OnDestroy)
```
