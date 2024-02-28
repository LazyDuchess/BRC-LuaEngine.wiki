# LuaPlayer - Inherits from [LuaBuiltInComponent](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaBuiltInComponent)
Represents a Player.

## Fields

### number NormalizedHP
Returns the player's normalized health.

### number MaxHP
Player's max health.

### number HP
Player's health.

### string AbilityName
Returns the Type name of the current ability, if any, otherwise returns `nil`.

Some possible values are `"GrindAbility"`, `"AirTrickAbility"`, `"DanceAbility"`, etc. Some mods, such as WallPlant, add their own Abilities.

### bool IsTooBusyForSuddenCutscenes

### bool IsBusyWithSequence

### bool IsDead

### bool IsAI
Whether this is a computer controlled/non-local player.

### number BoostCharge
Current boost charge this player has.

### number MaxBoostCharge
Maximum boost charge this player can have.

## Methods

### AddBoostCharge( number amount )
Gives the player boost charge.

### SetRotation( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) forward )
Sets the player rotation to face towards this vector smoothly.

### SetRotationHard( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) forward )
Sets the player rotation to face towards this vector instantaneously.

### GetHit( number damage, [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) damageDirection, string knockBackType )
Knocks the player, optionally causing damage.

`damageDirection` is the normalized vector where the damage is coming from.

Possible values for knockBackType are as follows:
* "Stationary"
* "Far"
* "Big"
* "ShieldBash"
* "Fall"
* "None"