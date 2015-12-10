## First of all
Dragon2D works both on windows and linux (hopefully).  

While developing, the engine can simply be built and run by executing
 * `buildAll.sh` or `buildAll.bat` to create the executables, editors, documentation and generally everything
 * `runGame.sh` or `runGame.bat` to trun a built game. 

All the build scripts currently do is running a series of dub commands. That is wonderfull if you want to get started. 
However, both on Windows and Linux you have deps or requirements that need to be installed before the engine can be built and run. 

## Linux 

### Dependencies and things you should have installed
* Libs:
  * sdl2
  * sdl2_mixer
  * sdl2_image
  * sdl2_ttf
 * Other requirements
  * The D Programming Language compiler, dmd
  * dub, the D package manager 

## Windows
You wont need any libs installed on your system since SDLs .dll files and any other dynamic lib for the windows build comes with the engine (see the engine folder). However you will still need 
 * The D Programming Language compiler, dmd 
 * dub, the D package manager

Also I highly reccomend to use Visual Studio with the VisualD extension, since working without an IDE on windows is hard sometimes. However certain nice things become a bit strange when doing so. 
 * You need to run dub's generate command to generate the Visual Studio solutions. How you can do that is coverd below. It was not automated yet. 
 * The different build configurations dont end up properly in the VisualD solution. If you want to edit an editor, you need to generate the solutions for the editor. If you want to edit the game itself, you have to generate the solution for the game, overwriting the one you created for the editor. Doing that on-the-fly with VS open will prompt you that the Solution has been changed. Click on "Reload all". Beside that, most things are fine. 

To generate a solution with dub, open up a console and type `dub generate visuald -c <configuration>`. See below for the configuration-option you will need. 

## A look inside 
Ok, now you have built the engine and run the demogame? Good. But there is more. 
In the root directory you can find several scripts, both for Eindows (.bat files) and for Linux systems (.sh files). Lets take a look at them. 

### But first
Lets look at the different parts of Dragon2D. 

 * The Library, d2dlib, is the core of Dragon2D. It is the runtime, the engine itself. And it cannot run itself. It lives in `source/lib`
 * The game utilizes the runtime. Dragon2D dosn't use a Scripting language - Insted the whole game-specific logic lives inside the game-part of the codebase, while everything engine-specific lives in the runtime. The source of the game is at `source/game`
 * The editors/tools (i.e. `uieditor`) also utilize the runtime. However they are used to modify assets. In case of the uieditor, its editing the User Interface of the engine. 

Every executable part of Dragon2D (the game and the editors) can be built with a different configuration of the dub project. The library however is a subpackage of Dragon2D and is always built when an executeable is built.

### So what do theses scripts do 
There are different configurations, each one must be built if you want to use every part of the engine. Every time you'd call `dub build -c <config>`.
The script to build everything will simply execute this for every configuration.

Now the `cleanup.*` will remove all files created by dub in the build process and `fullCleanup.*` will also remove generated VisualD projects. 

Documentation can be built with the `buildDocs.*` script. However that will do something else.
Since we want our documentation in html-format for every bit of the engine, it needed to include the whole source-directory. That is, in fact, a standalone build configuration. Then ddox is used to generate the Docs from that imaginary library (`dub build -c docs -b ddox`).

### What are the possible configurations?
 * game
 * uieditor
 * mapeditor (TBA)
 * docs (NOT buildable - building this without `-b ddox` will fuck things up and almost certainly not work!
