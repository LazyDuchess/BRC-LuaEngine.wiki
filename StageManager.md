# StageManager
This library lets you interact with the game's stage system.

## Fields

### [LuaStage](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaStage) StageManager.CurrentStage
Returns the currently loaded Stage.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) StageManager.OnStageInitialized
Called on Stage initialization. No arguments passed.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) StageManager.OnStagePostInitialization
Called after the current Stage is done initializing. No arguments passed.

## Methods

### StageManager.ExitCurrentStage( number targetStageID, number previousStageID )
Teleports you to a different Stage. If `previousStageID` isn't -1, you will spawn at the transition from this Stage to the new one, if there is one.