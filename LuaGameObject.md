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