# WorldHandler
This library lets you interact with the game world.

## Methods

### WorldHandler.PlacePlayerAt( [LuaPlayer](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaPlayer) player, [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) position, [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) eulerAngles, bool stopAbility = true )
Places the player at a specified position and rotation. Optionally stops their current ability.

## Fields

### [LuaPlayer](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaPlayer) WorldHandler.CurrentPlayer
Returns the current controlled player.

### [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) WorldHandler.CurrentCamera
Returns the current controlled camera.