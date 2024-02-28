# LuaGameObject
This class represents a Unity GameObject.

## Fields

### bool ActiveInHierarchy
Returns if the object is active in the hierarchy. For example, the object's Active might be set to True but they might still be inactive because of a parent object being inactive.

### bool Active
Whether the object is active and visible.

### number InstanceID
Returns the unique ID of this GameObject.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) OnDestroyed
Called when the GameObject is destroyed. No arguments are passed.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) OnPlayerTriggerEnter
Called when a Player enters the trigger. A [LuaPlayer](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaPlayer) is passed as the first and only argument.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) OnPlayerTriggerStay
Called as long as a Player stays on the trigger. A [LuaPlayer](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaPlayer) is passed as the first and only argument.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) OnPlayerTriggerExit
Called when a Player exits the trigger. A [LuaPlayer](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaPlayer) is passed as the first and only argument.

### string Name
Name of the GameObject.

## Methods

### [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) GetPosition()
Returns the XYZ position of this GameObject.

### SetPosition( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) position )
Sets the XYZ position of this GameObject.

### AddPosition( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) offset )
Adds to the XYZ position of this GameObject.

### [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) GetEulerAngles()
Returns the euler angles of this GameObject.

### SetEulerAngles( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) eulerAngles )
Sets the euler angles of this GameObject.

### Rotate( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) axis, number angle )
Rotates the GameObject around an axis.

### [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) GetForward()
Returns the forward vector of the GameObject.

### [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) Instantiate()
Clones the GameObject.

### Destroy()
Destroys the GameObject.

### [LuaScriptBehavior](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptBehavior) AddScriptBehavior( string luaBehaviorFilename )
Attaches a Lua script to this GameObject by its filename (Just the filename, not the full path, `.lua` extension included) and immediately executes it.