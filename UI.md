# UI
This library lets you interact with the game's UI.

## Methods

### UI.SetTextMeshProText( [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) gameObject, string text )
Sets the text in a TextMeshPro component, if the given GameObject has one attached.

### string UI.GetTextMeshProText( [LuaGameObject](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaGameObject) gameObject )
Returns the text in a TextMeshPro component, if the given GameObject has one attached.

### void UI.StartScreenShake( string screenShakeType, number duration, bool continuous )
Shakes the screen.

Possible values for `screenShakeType` are as follows:
* "Light"
* "Medium"
* "Heavy"
* "ExtraLight"
* "JustABitLighter"
* "UltraLight"