Compiling Dragon2D and the scripts on Linux is easy. On windows its hard(er).

## Deps
* Linux-only:
  * sdl2
  * sdl2_mixer
  * sdl2_image
  * sdl2_ttf
* Windows-only:
  * cygwin (If you use Visual Studio make shure you install cygwin after you installed VS so make etc. points at the cygwin version and not at any other one)
  * (for development easy only): VS2015 comed + VisualD

## Compilation
If cygwin is installed or you are on linux, compilation should be limited to a simple  `make`

## Running
Simply enter the Dragon2D root directory and enter `./engine/Dragon2D`