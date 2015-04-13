### GameInit

In the root directory of the game (engine/demogame in the codebase) there is a file galled GameInit.txt. 

In there, you can specify different settings with the syntax 
    
    #im a comment. starts with "#"
    key=name

The simplest GameInit is one simply saying
    
    title = Title

The engine (per default) also parses for the `debug` key (can be set to "true"), causing insted of a log.txt that everything is printed to the standard output. 

This file only should be parsed by `ResourceManager::Init()´ - the idea is that it gives the engine some hints (Title, Debugging, ...) but is seperated from other things as resolution. See [[File Specs: Settings]] for more information on settings. 

### See Also
 [[File Specs: Settings]]