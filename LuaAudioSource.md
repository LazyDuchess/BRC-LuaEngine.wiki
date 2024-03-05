# LuaAudioSource - Inherits from [LuaBuiltInBehaviour](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/LuaBuiltInBehaviour)
Represents an AudioSource.

## Methods

### LuaAudioSource.Play()
Plays the audio playback.

### LuaAudioSource.Stop()
Stops the audio playback.

### LuaAudioSource.Pause()
Pauses the audio playback.

### LuaAudioSource.SetMixerGroup( number mixerGroup )
Sets the Mixer Group for this audio source, basically the type of sound (SFX, Ambient, Music, etc.) so that it's properly affected by the game settings.

For possible values for `mixerGroup`, see [MixerGroups](https://github.com/LazyDuchess/BRC-LuaEngine/wiki/MixerGroups)