UI in Dragon2D is fully dynamic, meaning that interactions with elements will raise events and that UIs are not hardcoded but stored in handy files (.json at this point). 

So what comes in this file? 

### Header
The Header of the UI Definition files dosn't do much. It stores the name of the ui (might be used later) and the wrapper for the UI objects. 

    {
        "name": "Main Menu",
        "elements": [....see element object...],
    }

### elements section
A User Interface consists of many nested UI Elements. A single element can look like that:

    {
        "className": "d2d.game.ui.box",
        "name": "backgroundBox",
        "x": 0.1,
        "y": 0.5,
        "w": 0.2,
        "h": 0.4,
        "r": 0.1,
        "g": 0.3,
        "b": 0.5,
        "children": [ ...many more element objects...]
    }
    
While there are some arguments that will exist for every possible UIElement, every element can define its own data and store them. So text might have dedicated section for storing the TextSettings struct etc. 

While its perfectly possible to create user interfaces by editing the .json files, one can simply use the uieditor that is currently under development. 