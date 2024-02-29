# Getting Started
We'll create a simple Lua mod that forces us into the BMX movestyle when we load into a stage.

First, create a new, empty folder with any name you want. We'll use this folder as our workspace.

Create a new folder called `autorun` inside of our workspace:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/daf07f8e-82a6-4b03-a1f8-96e442696f3d)

Our script will live inside of this new folder. LuaEngine will automatically run any `.lua` scripts located in this directory on startup.

Create a new Text Document, give it a name that ends with the `.lua` extension. For example, `BMXScript.lua`.

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/6bf1057c-8d3f-4c0c-b17d-527e806e5b6c)

Now open the file in your text editor of choice and paste the following code into it:

```lua
local function OnStagePostInitialization()
	-- Grab the current player.
	local player = WorldHandler.CurrentPlayer
	-- Force them into BMX.
	player.SetCurrentMoveStyleEquipped(MoveStyles.BMX)
	player.SwitchToEquippedMoveStyle(true, false, false)
end

-- Register our OnStagePostInitialization function to run when the game is done loading into a stage.
StageManager.OnStagePostInitialization.Add(OnStagePostInitialization)
```

This very simple script defines a function that grabs the current player and equips the BMX movestyle on them, then registers that function to run when the game is finished loading any stage.

Save the script, then go back to your workspace directory and make it into a Zip archive.

With 7-Zip, you can do this by selecting all the contents of the folder, right clicking ->  7-Zip -> Add to "*.zip"

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/a452e238-2fa2-4374-a5aa-ebd355b60108)

You could also create a .zip archive from the beginning and work directly there.

Give your new .zip archive a filename ending with the `.luamod` extension.

The contents of your zip archive should now look like this:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/49bb8e45-4456-417a-8b1f-faf180b29aa1)

Now simply move this .luamod file anywhere inside your BepInEx plugins folder and it should work in-game!

To see what other kinds of scripts you can create, check out the [Script Types](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Script-Types) page.