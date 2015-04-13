### Settings

A setting file, verry similar to the [[GameInit|File Specs: GameInit]] files is a simple init file following the syntax

    #comment
    key=name

By default the engine searches for `$Gamepath/cfg/settings.cfg`, however with the commandline option -c you can specify another file - usefull for testing. Thats is btw the reason GameInit is seperated from the rest of the settings. 

The following settings are required to be set - it would be senseless to run the engine without them (though it might still work)
 * `width` width of the engine window
 * `height`height of the engine window
 * `isVsync` set to "true" if you want to use vsync
 * `channels` number of sound channels to allocate (if you have a soundplosion, set this to a high number)
 * `requestMP3` enables MP3 loading, requirs the dynamic librarys to be installed (dll in the engine folder on windows) on the system.
 * `requestOGG`, `requestMOD` and `requestFLAC` are the same as `requestMP3` 
 * `reuestJPG`, `requestPNG`, `requestTIF` and `requestWEBP` are the same as requestMP3 but for image formats

There are currently no other settings wich are paresd by the engine - you could add your own of course. 