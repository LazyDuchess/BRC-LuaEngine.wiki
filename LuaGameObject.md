# LuaGameObject
This class represents a Unity GameObject.

## Fields

### LuaGameObject LuaGameObject.Parent
Parent of this GameObject.

### [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) LuaGameObject.Velocity
Velocity of the object if it has a rigidbody.

### bool LuaGameObject.ActiveInHierarchy
Returns if the object is active in the hierarchy. For example, the object's Active might be set to True but they might still be inactive because of a parent object being inactive.

### bool LuaGameObject.Active
Whether the object is active and visible.

### number LuaGameObject.InstanceID
Returns the unique ID of this GameObject.

### string LuaGameObject.Name
Name of the GameObject.

## Methods

### static LuaGameObject LuaGameObject.New( string name )
Creates a new GameObject with the given name.

### LuaGameObject LuaGameObject.Find( string name )
Finds a direct child of this object by name. Inactive objects included.

### LuaGameObject LuaGameObject.FindRecursive( string name )
Searches through this object's hierarchy to find a child by its name. Inactive objects included.

### [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) LuaGameObject.GetLocalPosition()
Returns the local position of this GameObject.

### LuaGameObject.SetLocalPosition( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) position )
Sets the local position of this GameObject.

### [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) LuaGameObject.GetPosition()
Returns the position of this GameObject.

### LuaGameObject.SetPosition( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) position )
Sets the position of this GameObject.

### LuaGameObject.AddPosition( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) offset )
Adds to the XYZ position of this GameObject.

### [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) LuaGameObject.GetLocalEulerAngles()
Returns the local euler angles of this GameObject.

### LuaGameObject.SetLocalEulerAngles( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) eulerAngles )
Sets the local euler angles of this GameObject.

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
Retrieves a component from the GameObject by the component Lua class name. eg. `LuaPlayer`, `LuaScriptBehavior`, etc.

### [LuaScriptBehavior](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptBehavior) LuaGameObject.GetScriptBehavior( string luaBehaviorFilename )
Retrieves a Lua script from the GameObject by the Lua script filename. Just the filename, excluding the path but including the `.lua` extension.

### [LuaScriptStringValue](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptStringValue) LuaGameObject.GetStringValue( string name )
Retrieves a ScriptStringValue component from this GameObject, by its Name.

### [LuaScriptNumberValue](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptNumberValue) LuaGameObject.GetNumberValue( string name )
Retrieves a ScriptNumberValue component from this GameObject, by its Name.

### [LuaScriptComponentValue](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptComponentValue) LuaGameObject.GetComponentValue( string name )
Retrieves a ScriptComponentValue component from this GameObject, by its Name.

### [LuaScriptGameObjectValue](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaScriptGameObjectValue) LuaGameObject.GetGameObjectValue( string name )
Retrieves a ScriptGameObjectValue component from this GameObject, by its Name.

### LuaGameObject.SetStringValue( string name, string value )
Sets the value of a ScriptStringValue for this GameObject. If this GameObject does not have this value already it will create it.

### LuaGameObject.SetNumberValue( string name, number value )
Sets the value of a ScriptNumberValue for this GameObject. If this GameObject does not have this value already it will create it.

### LuaGameObject.SetComponentValue( string name, [LuaBuiltInComponent](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaBuiltInComponent) value )
Sets the value of a ScriptComponentValue for this GameObject. If this GameObject does not have this value already it will create it.

### LuaGameObject.SetGameObjectValue( string name, [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) value )
Sets the value of a ScriptGameObjectValue for this GameObject. If this GameObject does not have this value already it will create it.