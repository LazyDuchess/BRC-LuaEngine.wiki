# LuaGameObject
This class represents a Unity GameObject.

## Fields

### number InstanceID
Returns the unique ID of this GameObject.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) OnDestroyed
Called when the GameObject is destroyed. Arguments: ( LuaGameObject destroyedObject )

### string Name
Name of the GameOBject.

## Methods

### number[3] GetPosition()
Returns the XYZ position of this GameObject.

### SetPosition( number x, number y, number z )
Sets the XYZ position of this GameObject.

### AddPosition( number x, number y, number z )
Adds to the XYZ position of this GameObject.

### number[3] GetEulerAngles()
Returns the euler angles of this GameObject.

### SetEulerAngles( number pitch, number yaw, number roll )
Sets the euler angles of this GameObject.

### Rotate( number xAxis, number yAxis, number zAxis, number angle )
Rotates the GameObject around an axis.

### number[3] GetForward()
Returns the forward vector of the GameObject.

### [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) Instantiate()
Clones the GameObject.

### [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) Destroy()
Destroys the GameObject.