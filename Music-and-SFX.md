In this section, we will discuss how the music and soundeffects (SFX) are implemented.

# Global audio player
One of the global nodes of T-Stax is the `GlobalAudioPlayer`. The Global audio player is a node which handles all the functionality of playing music and sound-effects. Within the global audio player, all the sound-effects and music are preloaded within its script, so that developers would only need to add a single line to their code to play music or a sound effect. The global audio player has two public functions:

## play_music()

## initialize_sfx()