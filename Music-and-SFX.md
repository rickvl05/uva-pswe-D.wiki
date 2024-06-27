In this section, we will discuss how the music and sound effects (SFX) are implemented.

# Global audio player
One of the global nodes of T-Stax is the `GlobalAudioPlayer`. The Global audio player is a node which handles all the functionality of playing music and sound-effects. Within the global audio player, all the sound-effects and music are preloaded within its script, so that developers would only need to add a single line to their code to play music or a sound effect. The global audio player has two public functions:

## play_music()
This function takes the name of the music to be played as parameter, and if any volume needs to be added or subtracted. A string name is used instead of the audio stream directly, this has two reasons. Firstly, this approach allows us to encapsulate all audio streams within the global audio players itself, which makes it cost less lines of code within the code itself to play music or a sound effect. Secondly, `play_music()` uses a rpc call to synchronize the music across all players, and rpc calls are not able to take audio streams as parameter.

After the string is mapped to the corresponding audio stream, the private function `_play_music()` is called to play the actual music. When the music is finished, the global audio player will send a signal to itself and replay the music.

## initialize_sfx()
As `play_music()`, this function also takes a stringname as parameter instead of an audio stream directly. It also has the volume which is to be added or subtracted as parameter. On top of this, `initialize_sfx()` also has a parameter for the position where the sound effect originates from, if the sound_effect should only play for the player that instantiates it, and after which distance the sound effect shouldn't be hearable anymore. 

If the sound effect should be played for all players, an 'unreliable' rpc call is made. An unreliable rpc call means that packages are not acknowledged and can be lost. Since sound effects are not crucial to gameplay, are called often, and the game won't break if a sound effect won't play, an unreliable rpc call would be the greener choice for playing sound effects.

If a sound effect will play globally, players start off with calculating the distance from itself to the source position of the sound effect. This distance should uniquely decide how loud the sound effect will be played. Godot also has an audioplayer node which has this functionality built-in, however, this node comes with a lot of other calculations, so an own implementation has less overhead and is thus greener.

After the distance calculation, the function will create a new audioplayer to play the soundeffect, so that the sound-effect will play over the music and other sound effects. After that is done, the sound effect is played en then immediatly freed from memory.

If a sound effect should only be played for the player who initialised the sound effect, a different private function will be called (`_play_SFX_local`) which doesn't include the distance calculations, and thus omits extra work.
