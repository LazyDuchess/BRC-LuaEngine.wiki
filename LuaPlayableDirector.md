# LuaPlayableDirector - Inherits from [LuaBuiltInBehaviour](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaBuiltInBehaviour)
Represents a PlayableDirector attached to a GameObject.

## Fields

### number LuaPlayableDirector.Time
Current time of the timeline.

### number LuaPlayableDirector.Duration
Total duration of the timeline.

## Methods

### LuaPlayableDirector.SkipTo( number time, bool keepGameplayCamera = true )
Skips the timeline to a specified time. Optionally keeps the in-game camera, rather than setting it to the timeline camera.

### LuaPlayableDirector.Play()

### LuaPlayableDirector.Pause()

### LuaPlayableDirector.Stop()