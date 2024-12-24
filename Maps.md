Maps in Eldoria are conceived of as a two dimensional matrix of cells. There's no requirement that they be square, but they at best can be rectangular. Originally, maps were constructed entirely in code which, while romantic, was impractical for a variety of reasons. Very recent versions of the map code support constructing them via JSON. This isn't ideal either, but it has proven flexible and easier in practice than otherwise. Maps can establish warps between each other, enabling traversal between locations. This feature can also be established through JSON, but it's required that some coordination take place between the PowerShell code and the JSON definition. Maps can conditionally enable boundary wrapping which will permit an exit from any side of the map to wrap to the far side on the same axis (i.e. a "move east" command at Map Width - 1 = 0; otherwise an alert is published to the Message Window in the Navigator). Each cell of a Map is codified as a Map Tile. Map Tiles not only compose maps but act as the primary entry point for the combat system. Any Map Tile can contain zero or more Map Tile Objects that the player can interact with through the Command Parser. Map Tile Objects also act as "pocketable" items for the player's inventory.

## Map Tiles

Map Tile instances are the meat and potatoes of any map. Because maps are capable of being created via JSON, so too are Map Tiles. Some significant changes to the code were required to facilitate this, namely around how Scene Image instances were predefined and stored.

Map Tiles are composed of the following:

* Background Image; This is a Scene Image instance that will be displayed in the Scene Image Window in the Navigator. The nature of Scene Image is described in the Not-TUI article.
* Object Listing; A Linked List of Map Tile Object instances. A Map Tile is not required to have these, but any tile that wishes to garner player interaction outside of battle will require there be at least one and an appropriate response to a Command Phrase. These are facilitated via Target Of Filters.
* Exits - An array of Booleans that dictate the possibility of a player being able to exit the tile in any of the four Cardinal directions. 0 is north, 1 is east, 2 is south, and 3 is west.
* Battle Allowed - A Boolean flag stating if the combat system is allowed to engage on this tile or not.
* Encounter Rate - The chance of a battle encounter occurring on this tile between 0.0 and 1.0 (very rarely, if ever, should this value be set to 1.0 unless you want to piss off the player).
* Region Code - An unsigned number indicating both topology and a value to the combat system as to which kinds of enemies can be randomly encountered on this tile.

Map Tiles provide additional modest functionality such as the ability to query the Map Tile Objects in them, if any, and to, if enabled, check to see if a battle scenario is to be engaged though the BattleStep method.

## Map Tile Objects

Map Tile Objects are a complex piece of functionality that serve many purposes. On one hand, they're intended to be objects on any given Map Tile that the player can interact with. The nature of this interaction implies some complexity itself because the player can use other items on any specific item (granting that the intended use item passes the Target Of Filter on the target item), the player can use items on themselves (again, the rule of the Target Of Filter applies; the player has one themselves)

### Player Inventory

### Enemy Spoils Inventory

### Interactions (Target Of Filters)

### Warping

