# StageManager
This library lets you interact with the game's stage system.

## Fields

### number StageManager.CurrentStage
Returns the ID for the current stage.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) StageManager.OnStageInitialized
Called on Stage initialization. No arguments passed.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) StageManager.OnStagePostInitialization
Called after the current Stage is done initializing. No arguments passed.

## Methods

### StageManager.ExitCurrentStage( number targetStageID, number previousStageID )
Teleports you to a different Stage. If `previousStageID` isn't -1, you will spawn at the transition from this Stage to the new one, if there is one.

### string StageManager.GetInternalNameForStageID( number stageID )
Returns the internal name for the given Stage ID.

### string StageManager.GetLocalizedNameForStageID( number stageID )
Returns the localized display name for the given Stage ID.

### number GetStageIDForInternalName( string stageInternalName )
Returns the Stage ID for a stage's internal name.