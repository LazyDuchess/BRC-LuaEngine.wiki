# LuaPlayer - Inherits from [LuaBuiltInBehaviour](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaBuiltInBehaviour)
Represents a Player.

## Fields

### bool LuaPlayer.AllowClimb

### bool LuaPlayer.UserInputEnabled

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaPlayer.OnLandCombo

### [LuaEventHandler](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaEventHandler) LuaPlayer.OnDropCombo

### bool LuaPlayer.IsComboing

### number LuaPlayer.ScoreMultiplier

### number LuaPlayer.BaseScore

### bool LuaPlayer.Grounded

### number LuaPlayer.MoveStyleEquipped
Returns the player's equipped MoveStyle, even if they're on foot.

### number LuaPlayer.MoveStyle
Returns the current MoveStyle.

### number LuaPlayer.NormalizedHP
Returns the player's normalized health.

### number LuaPlayer.MaxHP
Player's max health.

### number LuaPlayer.HP
Player's health.

### string LuaPlayer.AbilityName
Returns the Type name of the current ability, if any, otherwise returns `nil`.

Some possible values are `"GrindAbility"`, `"AirTrickAbility"`, `"DanceAbility"`, etc. Some mods, such as WallPlant, add their own Abilities.

### bool LuaPlayer.IsTooBusyForSuddenCutscenes

### bool LuaPlayer.IsBusyWithSequence

### bool LuaPlayer.IsDead

### bool LuaPlayer.IsAI
Whether this is a computer controlled/non-local player.

### number LuaPlayer.BoostCharge
Current boost charge this player has.

### number LuaPlayer.MaxBoostCharge
Maximum boost charge this player can have.

> [!NOTE]
> The stuff below is not available on the latest stable release and is currently on the develop branch.

### [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) LuaPlayer.Velocity
The player's velocity.

## Methods

### LuaPlayer.ForceUnground( bool resetVisual )
Forces the player off the ground.

### LuaPlayer.AddBoostCharge( number amount )
Gives the player boost charge.

### LuaPlayer.SetRotation( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) forward )
Sets the player rotation to face towards this vector smoothly.

### LuaPlayer.SetRotationHard( [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) forward )
Sets the player rotation to face towards this vector instantaneously.

### LuaPlayer.GetHit( number damage, [Vector3](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/Vector3) damageDirection, string knockBackType )
Knocks the player, optionally causing damage.

`damageDirection` is the normalized vector where the damage is coming from.

Possible values for knockBackType are as follows:
* "Stationary"
* "Far"
* "Big"
* "ShieldBash"
* "Fall"
* "None"

### LuaPlayer.ChangeHP( number hp )
Damages the player.

### LuaPlayer.SetCurrentMoveStyleEquipped( number moveStyle )
Changes the player's currently equipped MoveStyle.

See [MoveStyles](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/MoveStyles) to retrieve the number for each MoveStyle.

### LuaPlayer.SwitchToEquippedMoveStyle( bool set, bool doAirTrick, bool doEffect )
Equips/Unequips the player's MoveStyle.

### LuaPlayer.LandCombo()

### LuaPlayer.DropCombo()

### LuaPlayer.AddScoreMultiplier()

### LuaPlayer.DoTrick( string trickName, int score )

### LuaPlayer.PlayVoice( number audioClipID, number voicePriority, bool fromPlayer = true )
See [AudioClipIDs](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/AudioClipIDs) for `audioClipID` and [VoicePriority](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/VoicePriority) for `voicePriority`.

> [!NOTE]
> The stuff below is not available on the latest stable release and is currently on the develop branch.

### LuaPlayer.RegainAirMobility()
Restores the player's ability to air dash and boost in the air.