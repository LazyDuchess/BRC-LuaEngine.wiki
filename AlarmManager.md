# AlarmManager
This library lets you do timed events.

## Methods

### string AlarmManager.CreateAlarm( [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) gameObject, number seconds, bool runPaused, function callback )
Creates an alarm. Attached to the lifetime of `gameObject`, runs `callback` in `seconds` seconds.

Returns the GUID for the alarm.

### AlarmManager.RemoveAlarm( [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) gameObject, string guid )
Removes an alarm from `gameObject` by its GUID.