## Welcome! 
That you are here means that you want to try and build Dragon2D (and maybe even use it). 
So how would you do this? The wiki itself (should *cough*) contain everything you need to use the engine.

Let's get some things out of the way:
  * Dragon2D works both on Windows and Linux 
  * Coding is required to work with the engine. Why? You will see later. 
  * At least the point of writing this, the engine is still a WIP. So don't expect too much?

And now the fun stuff!

## Dependencies
### Linux
* Libs:
  * sdl2
  * sdl2_mixer
  * sdl2_image
  * sdl2_ttf
* Other requirements
  * The D Programming Language compiler, dmd (ldc and co. might work too, but i did not test that)
  * dub, the D package manager 
  * git

### Windows
You wont need any libs installed on your system since SDLs .dll files and any other dynamic lib for the windows build comes with the engine (see the engine folder). However you will still need 
 * The D Programming Language compiler, dmd (ldc and co. might work too, but i did not test that)
 * dub, the D package manager
 * git

I also reccomend using [VisualD](http://rainers.github.io/visuald/visuald/StartPage.html) on windows. Works well with VS2015 at least! Note that you will have to run `dub generate -c <configuration>` each time you want to work on a different part of the engine/game. It will default to the game though.

## Getting all the files
If you have you deps set up, the next step is to get the engine and the game files to your computer. 
The easiest way to do so is, in some safe place like `~/projects/`, clone the Dragon2D main repository:

    git clone https://github.com/DregginGames/Dragon2D.git
    cd Dragon2D

This will clone the engine itself. This will include tools like the mapeditor but no game or source code for a game is inside of that repository. So you will need that next. Inside cloned repo, do the following

    git clone https://github.com/DregginGames/Dragon2Dgame.git game

Note that we clone it in a folder called game - that is importand. If you don't want this, you can always change all the scripts though.... 
The game folder is ignored in the parent git repository. This marks a nice line between the engine and game-specific code.

## Build and Run!
If you followed the guide above, building the engine should be no more than 

    buildAll.sh (or buildAll.bat) 

If that runs without problems: HURRAY! Now you can run the demogame you just cloned by 
   
    runGame.sh (or runGame.bat)







## A look inside 
Ok, now you have built the engine and run the demogame? Good. But there is more. 
Let's look at the different parts of Dragon2D. 

 * The Library, d2dlib, is the core of Dragon2D. It is the runtime, the engine itself. And it cannot run itself. It lives in `source/lib`
 * The game utilizes the runtime. Dragon2D dosn't use a Scripting language - Insted the whole game-specific logic lives inside the game-part of the codebase, while everything engine-specific lives in the runtime. The source of the game is at `game/source`
 * The editors/tools (i.e. `mapeditor`) also utilize the runtime. However they are used to modify assets. In case of the uieditor, its editing the User Interface of the engine. They also live in `source/<toolname>` 

Every executable part of Dragon2D (the game and the editors) can be built with a different configuration of the dub project. The library however is a subpackage of Dragon2D and is always built when an executeable is built.

### And whats with the scripts?
There are different configurations, each one must be built if you want to use every part of the engine. Every time you'd call `dub build -c <config>`.
The script to build everything will simply execute this for every configuration.

Now the `cleanup.*` will remove all files created by dub in the build process and `fullCleanup.*` will also remove generated VisualD projects. 

Documentation can be built with the `buildDocs.*` script. However that will do something else.
Since we want our documentation in html-format for every bit of the engine, it needed to include the whole source-directory. That needs a standalone build configuration. Then ddox is used to generate the Docs from that imaginary library (`dub build -c docs -b ddox`).

The deploy scripts are not nice yet. `the deploy.sh` is actually unimportand unless you are the build server. The others will probably not work, either. 

### What are the possible configurations?
 * game
 * uieditor (not anything usefull at the moment)
 * mapeditor
 * docs (NOT buildable - building this without `-b ddox` will fuck things up and almost certainly not work!
