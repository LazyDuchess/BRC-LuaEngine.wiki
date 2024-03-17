## Behavior Scripts
Behavior scripts are located at `lua/behavior` and any subdirectories.

Behavior scripts **MUST** have unique filenames, as [LuaScriptBehavior](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptBehavior) components refer to them by their filename. A good way to achieve this is by prefixing your script names with your username and/or plugin name, e.g. `luaengine.Billboard.lua`

These scripts run on initialization in [LuaScriptBehavior](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptBehavior) components that point to them.

A local variable named `script` is passed to Behavior scripts, holding a reference to the [LuaScriptBehavior](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptBehavior) running the script.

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