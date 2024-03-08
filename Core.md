# Core
This library lets you access core game functions and run custom code every tick.

## Fields

### string Core.LuaEngineVersion
Returns the current version of LuaEngine. E.g. `0.3.1`

### number Core.DeltaTime
Returns the time elapsed since the last frame was rendered, in seconds. This can be used to make movements frame independent.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) Core.OnAlwaysUpdate
Called every frame. No arguments passed.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) Core.OnFixedUpdate
Called every physics update while the game is unpaused. No arguments passed.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) Core.OnUpdate
Called every frame while the game is unpaused. No arguments passed.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) Core.OnLateUpdate
Called after all Update events every frame while the game is unpaused. No arguments passed.