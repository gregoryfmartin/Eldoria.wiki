Maps in Eldoria are conceived of as a two dimensional matrix of cells. There's no requirement that they be square, but they at best can be rectangular. Originally, Maps were constructed entirely in code which, while romantic, was impractical for a variety of reasons. Very recent versions of the Map code support constructing Maps via JSON. This isn't ideal either, but it has proven flexible and easier in practice than otherwise. Maps can establish warps between each other, enabling traversal between locations. This feature can also be established through JSON, but it's required that some coordination take place between the PowerShell code and the JSON definition. Maps can conditionally enable boundary wrapping which will permit an exit from any side of the Map to wrap to the far side on the same axis (i.e. a "move east" command at Map Width - 1 = 0; otherwise an alert is published to the Message Window in the Navigator). Each cell of a Map is codified as a MapTile. MapTiles not only compose Maps but act as the primary entry point for the combat system. Any MapTile can contain zero or more MapTileObjects that the Player can interact with through the Command Parser. MapTileObjects also act as "pocketable" items for the Player's inventory.

## Map Tiles

MapTile instances are the meat and potatoes of any Map. Because Maps are capable of being created via JSON, so too are MapTiles. Some significant changes to the code were required to facilitate this, namely around how SceneImage instances were predefined and stored.

MapTiles are composed of the following:

* BackgroundImage; This is a SceneImage instance that will be displayed in the Scene Image Window in the Navigator. The nature of SceneImage is described in the Not-TUI article.
* ObjectListing; A Linked List of MapTileObject instances. A MapTile is not required to have these, but any tile that wishes to garner Player interaction outside of battle will require there be at least one and an appropriate response to a Command Phrase. These are facilitated via Target Of Filters.
* Exits - An array of Booleans that dictate the possibility of a Player being able to exit the tile in any of the four Cardinal directions. 0 is north, 1 is east, 2 is south, and 3 is west.
* BattleAllowed - A Boolean flag stating if the combat system is allowed to engage on this tile or not.
* EncounterRate - The chance of a battle encounter occurring on this tile between 0.0 and 1.0 (very rarely, if ever, should this value be set to 1.0 unless you want to piss off the Player).
* RegionCode - An unsigned number indicating both topology and a value to the combat system as to which kinds of enemies can be randomly encountered on this tile.

