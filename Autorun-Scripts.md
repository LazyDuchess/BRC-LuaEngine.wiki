## Autorun Scripts
Autorun scripts are located at `lua/autorun` and any subdirectories.

These scripts run as soon as possible, when the game starts.

You can change the execution order of scripts by inserting the `--PRIORITY: (number)` comment anywhere inside of an Autorun script, with lower numbers running first.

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