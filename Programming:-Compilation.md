### Compile the code

Dragon2D is written in C++ and uses ChaiScript as a scripting language. 

The dependencies of Dragon2D are the following:
 * [SDL2](http://libsdl.org/)
 * [SDL2_ttf](https://www.libsdl.org/projects/SDL_ttf/)
 * [SDL2_image](https://www.libsdl.org/projects/SDL_image/)
 * [SDL2_mixer](https://www.libsdl.org/projects/SDL_mixer/)
 * TailTipUI (included in the source)
 * [Chaiscript](http://chaiscript.com/) (for simplification also included in the source) 

To compile Dragon2D on linux/mac/unixlike make shure you have the newest version of `clang` installed (`gcc` does it, too, but is slower and you need to change the makefiles!). Then hit `make`. 
On windows simply load the solution in the win-folder. 

### Release
To release a finished game you can just do `make pack`. That will pack the current release and even pack it into a tarball. On windows select the target "Release Packed" and it will also create a .zip file (soon be added!). Note that for debianish-systems there is a install-deps-script that can be shipped with you game.
