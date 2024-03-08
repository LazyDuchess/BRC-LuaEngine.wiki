# Engine
This library lets you interact with the Unity Engine.

## Methods

### [LuaScriptBehavior](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptBehavior)[] Engine.FindScriptBehaviors( string ScriptFileName, bool includeInactive )
Returns an array of all scripts of a specified filename in the scene.

### [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject)[] Engine.GetGameObjects( bool includeInactive )
Returns an array of all loaded GameObjects. Optionally also includes inactive objects.

### [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) Engine.FindGameObjectByName( string name )
Finds a GameObject by its name. Does not include inactive objects.