# LuaScriptBehavior - Inherits from [LuaBuiltInBehaviour](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaBuiltInBehaviour)
Represents a Lua Script component attached to a GameObject.

## Fields

### string LuaScriptBehavior.ScriptName
Returns the Lua script filename, including the `.lua` extension. Not the full path - just the filename.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnStart
Called when the Component is started. No arguments are passed.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnDestroy
Called when the Component is destroyed. No arguments are passed.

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

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnCollisionEnter
Called when something enters collision. A [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) is passed as the first and only argument.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnCollisionStay
Called when something stays in collision. A [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) is passed as the first and only argument.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnCollisionExit
Called when something exits collision. A [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) is passed as the first and only argument.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnPlayerCollisionEnter
Called when a Player enters collision. A [LuaPlayer](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaPlayer) is passed as the first and only argument.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnPlayerCollisionStay
Called as long as a Player stays on collision. A [LuaPlayer](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaPlayer) is passed as the first and only argument.

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaGameObject.OnPlayerCollisionExit
Called when a Player exits collision. A [LuaPlayer](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaPlayer) is passed as the first and only argument.