# LuaEventHandler
This class is used to call back to Lua functions internally.

## Methods

### string LuaEventHandler.Add( function func )
Adds a callback to the event, returns a GUID for the added callback.

### LuaEventHandler.Remove( string GUID )
Removes a callback from the event by its GUID.

### LuaEventHandler.Clear()
Removes all callbacks.

### LuaEventHandler.Invoke( args )
Runs all callbacks.