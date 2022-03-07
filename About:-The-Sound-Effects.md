Sound effects come courtesy of work done by [Shiru](https://shiru.untergrund.net/aboutme.shtml) and [Robin Verhagen-Guest](https://github.com/Threetwosevensixseven/ayfxedit-improved). Thanks chaps.

Effects are pretty simple to create and use. Using a windows program '[ayfxedit](https://github.com/Threetwosevensixseven/ayfxedit-improved/releases)' you create a collection of individual effects and save them together in a 'bank'. This is included in your code - in this case at the end of the ayfx player module - and initialised at the start of the program.

```
    ld   hl,AYFXPLAYER._soundbank
    call AYFXPLAYER._INIT
```

Once you're used to the editor the effects are simple to make. Using the editor is [detailed elsewhere](https://github.com/Threetwosevensixseven/ayfxedit-improved#ay-sound-fx-editor-improved) so I won't repeat instructions here.

**Using effects**  
To play a sound in-game simply load A with the number of the effect you want to play and call the routine used to start it:

```
    LD   A,1   ; They are numbered from 1, not 0.
    CALL AYFXPLAYER._PLAY
```

There are 3 channels for effects. When you already have 3 effects playing at one time the longest sounding one is chosen to be retired and replaced with the new effect.

The player needs to be called regularly, more or less exactly once every 1/50th of a second, and in the case of the zx81gameframe code this is achieved by calling it from the display interrupt. If you're not using interrupts then calling it at the loop point of your game is ok as long as the game runs with a fairly consistent rate.

