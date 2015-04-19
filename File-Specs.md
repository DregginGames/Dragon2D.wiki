All file formats the engine uses are specified.
For audio, video, textures, scripts, fonts, maps und textfiles there exist db files. They are located in the folder where the resources are located, too.
There you should put in every file you use, since the ResourceManager uses these files. They MUST exist and have the following syntax:

`filepath+filename+ending\n`

Example:

    characters/dragon/fire.ogg
    characters/dragon/landing.ogg

* [[GameInit.txt|File Specs: GameInit]]
* [[Settings|File Specs: Settings]]
* Audio: Audio files can be all files supported by SDL_MIXER. You can use OGG, MOD, FLAC and MP3. Request them in the engines settings.cfg!
* Video: Video files are currently not supported
* Textures: All normal image files (png, jpg, bmp, tga, ...)
* [[Scripts|Scripting]]
* Fonts: Dragon2D uses TTF fonts
* [[Shaders:Programming: Shaders]]
* [[Maps|File Specs: Mapping]]
* [[Textfiles|File Specs: Textfiles]]