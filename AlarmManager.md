# AlarmManager
This library lets you do timed events.

## Methods

### AlarmManager.CreateAlarm( [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) gameObject, number seconds, bool runPaused, function callback )

### UI.SetTextMeshProText( [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) gameObject, string text )
Sets the text in a TextMeshPro component, if the given GameObject has one attached.

### string UI.GetTextMeshProText( [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) gameObject )
Returns the text in a TextMeshPro component, if the given GameObject has one attached.

### UI.StartScreenShake( string screenShakeType, number duration, bool continuous )
Shakes the screen.

Possible values for `screenShakeType` are as follows:
* "Light"
* "Medium"
* "Heavy"
* "ExtraLight"
* "JustABitLighter"
* "UltraLight"

### UI.FadeInAndOut( number durationIn, number durationStay, number durationOut )
Fades the screen into black in `durationIn` seconds, stays black for `durationStay` seconds then fades out in `durationOut` seconds.

### UI.ShowNotification( string text )
Shows a notification the player has to press A to close.

### UI.ResetCamera()
Resets the game camera transform.