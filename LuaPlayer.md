# LuaPlayer - Inherits from [LuaBuiltInComponent](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaBuiltInComponent)
Represents a Player.

## Fields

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

### SetRotation( number forwardX, number forwardY, number forwardZ )
Sets the player rotation to face towards this vector smoothly.

### SetRotationHard( number forwardX, number forwardY, number forwardZ )
Sets the player rotation to face towards this vector instantaneously.