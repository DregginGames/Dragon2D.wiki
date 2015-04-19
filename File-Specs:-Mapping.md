This is about the file format that maps are stored with. See [[Mapping]] for the process of creating them.
# Mapfiles 
Map files are XML files - more or less. 
They dont need an XML-Version tag and, depending on how derpy HoardXML is, might ignore simple errors in the file structure

A MapXML is seperated in 3 areas - the mapinfo, script and mapdata, all put in a `<map></map>`-tagblock.

### The Map-Tag
The map-tag holds the content of a mapfile. Every other tag must be a sub-tag of this. A possible attribute is ´name´ wich might be used for scripting.

### Mapinfo
Somewhere within the map-tag (i recommend to put it at the beginnig, who knows what the editor will do), there should be the info-tag. It holds informations about the maps size, the walk-boundarys, level-streaming and tilsize modification.

**Subtags are:**
 * `mapsize`. The size (in tiles) of the map. Attributes are `width` and `height`.
 * `walkable`. The distance(in tiles) from the right and left(`x`) and from the upper and lower(`y`) screen edges.
 * `stream`. Holds settings for level streaming. Currently there is only `teleport`, wich, if set to "true", forces teleports insted of streamed levels
 * `tilesize`. Modifies the size of the tiles. If `keepRatio` is "true", all tiles will have thier original w/h-ratio, but widht and height of the map will be changed to accomplish this. `tileratio` modifies the ratio betweet width and height of the tiles. 

### Script
Maps can (and should) hold their own scripts. The language is ChaiScript wich is well integrated with the engine. See [[Scripting]] for more information. The tag that is used is `<script>`. It has no attributes.
You could, to give an useable example, implement triggers here. A trigger with name "Foo" will call, if triggerd, the OnFoo-function wich should live inside this tag.

### Mapdata
The Mapdata-area holds all layers, triggers, streamareas, ... that the map uses.
All mapdata-tags must be within the `<mapdata>`-tag.

**Different contents are:**

**_Layer_** - Layers hold the actual tile-data of the map. A `<layer>` must have an `id` (higher number means that the layer is renderd on a higher position) and a `tileset` (see [[File Specs: Tilesets]]). You can also provide a `default`-tile wich is renderd in case that for a tile-position no tile was set (usefull for big grass/water/... areas and such things). Setting `default` to '-1' or `nodefault` to 'true' prevents this.
The only subtag for layers is the `tile` tag. It has a position, `x` and `y`, and the `id` of the tile you want to render on that position.

**_streaminglayer_** - Not a real layer, but `<streaminglayer>` can hold `<streambox>`es. Those are areas that, if entered by a Player, stream a level or teleport the player. `<streambox>` has the following attributes:
 * `teleport`. If "true", the level wont be streamed but a teleport is indicated. 
 * `x` and `y`. the position of the streambox on the map
 * `w` and `h`. The size of the streambox. Setting to both to '0' would be a single tile.
 * `map`. The map to stream/teleport to
 * `sx` and `sy` The position to stream the map at. This will be the point where the Upper left edge (0,0) of the map that is loaded will be placed. 
 * `sox` and `soy` The offset of the streamed map. 

**_clippinglayer_** - Again, not a *real* layer. It holds the clipping-boxes (areas that are not walkable (walls, lava, ...)) of the map. Below the `<clippinglayer>`-tag you can put `<clippbox>`es. They have a `x` and `y`-position and a widht and height (`w`and `h`). Again, 0-height/widht means that only one tile is affected. 

**_triggerlayer_** - Triggers are areas that, if entered by the focused object (See in [[Game Objects]]), call a script function. Below the `<triggerlayer>` there can be multiple `<trigger>`tags. They have a position and size (`x`,`y`,`w`,`h` as seen above) and a `name`. If one is triggerd a script-function is called. The name of the function should be `On[Name]`, [name] being the exact same as the content of the `name`-attribute. 

### Example
An example map-file can be found [here](https://github.com/DregginGames/Dragon2D/blob/master/engine/demogame/map/testmap.xml)