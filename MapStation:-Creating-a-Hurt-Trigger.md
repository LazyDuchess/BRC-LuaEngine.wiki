# MapStation: Creating a Hurt Trigger
This tutorial assumes you've already read the [Getting Started with MapStation](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Getting-Started-with-MapStation) page.

Now that we have our Project set up and ready to go, we'll code a Hurt Trigger script that will damage and knock us back when we touch it, with the damage being customizable via the Unity inspector.

First things first, create a Sphere. This will act as our trigger

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/e3c75016-498e-4d99-855c-3097c5e13401)

Set its Layer to `TriggerDetectPlayer` and check the `Is Trigger` box in its `Sphere Collider` component

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/9ff4bd07-95d4-4348-8298-dceb67fac6e1)

Now, add the following Components:

A `ScriptBehavior`, set its `Lua Script Name` to `doctorpolo.triggerhurt.lua`. This will be the filename of our behavior. It has to be unique, so I recommend you prefix it with your map and/or username.

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/ba979cac-0273-4abd-9b52-407c07798a1c)

A `ScriptNumberValue`, set its `Name` to `doctorpolo.triggerhurt.Damage` and its `Value` to `1`. This will be how much damage the trigger will cause to the player. As usual, unique names are better, to prevent potential collisions.

The components on your Sphere should now look something like the following:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/bac80c0c-d336-437a-bcf9-b0b3d6ef90d8)

Now, save your scene, and let's start writing the Lua code.

As usual, create a new folder for your Lua files. Inside of that folder, create a `behavior` subdirectory. This is where Lua scripts that can be attached to objects go.

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/d5473bf6-1f67-4b2f-9dcd-0f46c6d74b43)

Inside of the `behavior` folder, create a new Lua file named `doctorpolo.triggerhurt.lua`. Write the following code:

```lua
-- Grab the Damage value we set in the Unity Editor.
local damage = script.GameObject.GetNumberValue("doctorpolo.triggerhurt.Damage").Value

local function OnPlayerTriggerEnter(player)
	-- Leave early if the player is an NPC.
	if player.IsAI then return end
	-- Damage the player using the damage we set in the Unity Editor.
	-- GetForward() is used for the direction where the damage came from, this will make the player get knocked backwards.
	-- "Big" is the knockback animation.
	player.GetHit( damage, player.GameObject.GetForward(), "Big")
	-- Shake the screen a bit.
	UI.StartScreenShake( "Medium", 0.2, false )
end

-- We add the function we wrote earlier to the OnPlayerTriggerEnter event to our script, so it will be called when a player enters the Sphere trigger.
script.OnPlayerTriggerEnter.Add(OnPlayerTriggerEnter)
```

***


Let's break it down:

```lua
local damage = script.GameObject.GetNumberValue("doctorpolo.triggerhurt.Damage").Value
```

This line grabs the Damage we declared earlier in the Unity Editor and stores it in the `damage` local variable.

***

```lua
local function OnPlayerTriggerEnter(player)
```

Here we begin a local function called `OnPlayerTriggerEnter`, taking a parameter named `player`.

***

```lua
if player.IsAI then return end
```

If the player is an AI - so not a character controlled by the player, we simply return, which ends the function, so nothing will happen to this player.

***

```lua
player.GetHit( damage, player.GameObject.GetForward(), "Big")
UI.StartScreenShake( "Medium", 0.2, false )
```

Here, we hit the player, removing `damage` HP and knocking them backwards with the `Big` knockback animation. Then, we shake the screen with `Medium` intensity for 0.2 seconds.

***

```lua
end
```

Finally, we finish the function.

***

```lua
script.OnPlayerTriggerEnter.Add(OnPlayerTriggerEnter)
```

Here we actually attach the local function we declared earlier to our `script`'s `OnPlayerTriggerEnter` event, so our function will be called when a player enters our trigger.

***

Now, let's create a `zip` file for our Lua scripts:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/be2be679-98d2-48dd-8c9c-8628f02b2ac0)

Let's rename it to `lua.luamod`, the file and its contents should look as follows:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/2f0374cf-0844-4282-bb52-77d6683567c8)

Back to the Unity project, we should now move our newly created `lua.luamod` file to our Map's folder so that it's automatically packaged for us when we publish to Thunderstore:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/ae5301a8-6770-4a6a-867b-7ff2cf050791)

Let's also copy it to our `BepInEx/plugins` folder (optionally in a subdirectory) so that the scripts load when we build the Map locally:

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/ef7b2e6f-e2ec-4afa-b3c0-945b13b01815)

Make sure you've given your Map a proper display name and everything and let's build it!

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/a71e91d8-66ab-4fc7-bb36-e2d6cd8d8cd0)

![image](https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/1e5788e4-6e9e-4d1e-8827-b5ee6125447a)

***

Walking into the sphere should now damage your player character!

https://github.com/LazyDuchess/BRC-LuaEngine/assets/42678262/35086158-99ff-44dc-9545-ec821b477bdd


***

Check out the libraries, classes, etc. We've used on the sidebar to the right of the Wiki to learn more.