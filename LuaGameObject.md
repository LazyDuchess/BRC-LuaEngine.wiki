# LuaGameObject
This class represents a Unity GameObject.

## Fields

### [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) LuaGameObject.Velocity
Velocity of the object if it has a rigidbody.

### bool LuaGameObject.ActiveInHierarchy
Returns if the object is active in the hierarchy. For example, the object's Active might be set to True but they might still be inactive because of a parent object being inactive.

### bool LuaGameObject.Active
Whether the object is active and visible.

### number LuaGameObject.InstanceID
Returns the unique ID of this GameObject.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnDestroyed
Called when the GameObject is destroyed. No arguments are passed.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnTriggerEnter
Called when something enters the trigger. A [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) is passed as the first and only argument.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnTriggerStay
Called when something stays in the trigger. A [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) is passed as the first and only argument.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnTriggerExit
Called when something exits the trigger. A [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) is passed as the first and only argument.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnPlayerTriggerEnter
Called when a Player enters the trigger. A [LuaPlayer](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaPlayer) is passed as the first and only argument.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnPlayerTriggerStay
Called as long as a Player stays on the trigger. A [LuaPlayer](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaPlayer) is passed as the first and only argument.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnPlayerTriggerExit
Called when a Player exits the trigger. A [LuaPlayer](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaPlayer) is passed as the first and only argument.

### string LuaGameObject.Name
Name of the GameObject.

## Methods

### LuaGameObject LuaGameObject.FindRecursive( string name )
Searches through this object's hierarchy to find a child by its name.

### [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) LuaGameObject.GetPosition()
Returns the XYZ position of this GameObject.

### LuaGameObject.SetPosition( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) position )
Sets the XYZ position of this GameObject.

### LuaGameObject.AddPosition( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) offset )
Adds to the XYZ position of this GameObject.

### [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) LuaGameObject.GetEulerAngles()
Returns the euler angles of this GameObject.

### LuaGameObject.SetEulerAngles( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) eulerAngles )
Sets the euler angles of this GameObject.

### LuaGameObject.Rotate( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) axis, number angle )
Rotates the GameObject around an axis.

### [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) LuaGameObject.GetForward()
Returns the forward vector of the GameObject.

### [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) LuaGameObject.Instantiate()
Clones the GameObject.

### LuaGameObject.Destroy()
Destroys the GameObject.

### [LuaScriptBehavior](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptBehavior) LuaGameObject.AddScriptBehavior( string luaBehaviorFilename )
Attaches a Lua script to this GameObject by its filename (Just the filename, not the full path, `.lua` extension included) and immediately executes it.

### [LuaBuiltInComponent](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaBuiltInComponent) LuaGameObject.GetLuaComponent( string componentName )
Retrieves a component from the GameObject by the component Lua class name. eg. LuaPlayer, LuaScriptBehavior, etc.