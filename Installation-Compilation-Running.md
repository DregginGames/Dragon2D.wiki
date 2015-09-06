Compiling Dragon2D and the scripts on Linux is easy. On windows its hard(er).

## Deps
* Linux-only:
  * sdl2
  * sdl2_mixer
  * sdl2_image
  * sdl2_ttf
* Windows-only:
  * cygwin
  * (for development easy only): VS2015 comed + VisualD

### More about cygwin
Cygwin is used to run the make files - while Visual studio is able to deal with the main project, it cannot build the scripts to the objects that easy. Thats why i decided to use cygwin.
If you never installed cygwin, you can either do a full installation or install the base packages + all devel packages. These are needed for gnu-make (the one from visual studio sucks). 

## Compilation
If cygwin is installed or you are on linux, compilation should be limited to a simple  `make`

## Running
Simply enter the Dragon2D root directory and enter `./engine/Dragon2D`