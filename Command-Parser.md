# Command Parser Grammar

For a variety of reasons, the grammar of the Command Parser in this game is highly simplified. Some of the more crucial reasons are highlighted below:

* Scope. This game isn't intended to be incredibly large and complex, so the grammar doesn't need to be expanded upon too deeply.
* Simplicity. A simple grammar is easy to learn for users and has the added benefit of being easily scalable should the desire arise.
* Technical. The space allotted for typing commands in is only eighteen (18) Buffer Cells in width. This doesn't leave a lot of room for complex phrase structures.

# Lexical Structure of Command Phrases

The Lexical Structure of a valid Command Phrase is as follows:

`[Verb Phrase] ([Object])`

The Command Parser has the responsibility of validating that any Command Phrase the user enters adheres to this schema. The following properties are true about a Command Phrase with regard to its Lexical Structure:

* At a minimum, the leading Verb Phrase is required. An Object is optional; more on this will be covered in the next property.
* The Object has a relationship with the Verb Phrase in the sense that select Object Specifiers are only valid with select Verb Phrase Specifiers. For example, the Command Phrase "move north" represents a valid Object Specifier relationship with a Verb Phrase Specifier. Conversely, the Command Phrase "take north" represents an invalid Object Specifier relationship with a Verb Phrase Specifier.

These properties allow the Command Phrases to remain as close to natural language utterances in English.

# Command Phrase Execution Validity and Scope

Command Phrase Execution Validity is in part a function of the Command Phrase Execution Scope. Command Phrase Execution Scope is in part determined by the following factors:

* The player's current coordinates on the current map. This aspect considers Tile Map Properties of both the current map tile and adjacent ones. For example, movement into an adjacent map tile may be disallowed from an easterly direction but allowed from either a north, south, or west one. If the player is on a map tile that's adjacent to such a tile and the player enters the Command Phrase "move east," this would constitute an invalid Command Phrase since it's outside the Command Phrase Execution Scope as dictated by the heuristics.
* The Object declared in the Command Phrase. Although this function isn't covered in this document for scope reasons, an Object has the final say if a Verb Phrase is valid to execute against it and consequently to execute it if it is.

This ultimately leads to speak of Verb Phrase Targets. These are either explicit (declaring an Object in the Command Phrase; this Object is the Verb Phrase Target) or implicit (Command Phrases that lack an Object Specifier imply their target to be the World Tile that the Player is in).

# Parser Responses

Responses from the parser are printed in two areas in the game play area: the Command Window in the Command History Tracker and in the Game Messages Window.

## Command History Tracker

Composing the four Buffer Cell Rows above the visual Divider Line in the Command Window is the Command History Tracker. Command Phrases that the user types into the Input Area will be stored here. The Command History Tracker will only keep the four most recent Command Phrases regardless of their validity. Command Phrases enter the Command History Tracker from the bottom and exit from the top.

The Command History Tracker will color entered Command Phrases based on their validity according to the Command Parser. If the Command Parser determines that an entered Command Phrase is valid, it will first insert the Command Phrase into the Command History Tracker with a green color and then act on the phrase. Conversely, if the Command Parser determines that an entered Command Phrase is invalid, it will first insert the Command Phrase into the Command History Tracker with a red color, then issue a message to the Game Messages Window to print an Invalid Command Phrase message, appending to it the Command Phrase the user entered.

# Valid Specifiers

This section details a list of valid specifiers. Verb Phrase Specifiers are listed first, followed by a list of valid Object Specifiers. These lists lack consideration for Verb-Object relationships as they pertain to composing valid Command Phrases. A second listing will provide Verb-Object permutations that constitute valid Command Phrases.

Note also that the Command Parser permits abbreviations most of these specifiers. For specifiers that support abbreviations, it will be called out in paratheses next to the specifier. Note also that specifiers, when input into the Command Parser, are case insensitive.

## Verb Phrase Specifiers

* Move (m)
* Climb (cl)
* Enter (en)
* Exit (ex)
* Look (l)
* Examine (exa)
* Get (g)
* Take (t)
* Drop (d)
* Inventory (i)
* Use (u)
* Equip (eq)
* Open (o)

Note that the verbs Get and Take are synonymous with each other and exist for convenience.

## Object Specifiers

Note that there are far more Object Specifiers than there are Verb Specifiers, and that as of the time of writing, effective abbreviations for Object Specifiers don't exist simply because of the lexical complexity of doing so.

* Tree
* Ladder
* Rope
* Wall
* Stairs
* Pole
* Door
* Chest
* Box
* Crate
* Desk
* Drawer
* Mirror
* Table
* Lamp
* Curtain
* Blinds
* Window

## Valid Phrase Permutations

These general guidelines specify valid Phrase Permutations that could be used for the Command Parser. The benefit of changing over to this structure is that second-order Verbs can be namespaced, effectively allowing for further abbreviations.

* Move (m)
    * North (n)
    * South (s)
    * East (e)
    * West (w)
* Climb (cl)
    * Up (u) [Object] (Environment Object on Tile)
    * Down (d) [Object] (Environment Object on Tile)
* Enter (en) [Object] (Environment Object on Tile)
* Exit (ex)
* Look (l)
* Examine (exa) [Object] (Inventory Item in Inventory)
* Get (g) [Object] (Inventory Item on Tile)
* Take (t) [Object] (Inventory Item on Tile)
* Drop (d) [Object] (Inventory Item in Inventory)
* Inventory (i) (Changes Game Mode to Inventory)
* Use (u) [Object] (Inventory Item in Inventory)
* Equip (eq) [Object] (Inventory Item in Inventory)
* Open (o) [Object] (Environment Object on Tile)

# Technical Implementation

Several attempts were made to determine the most effective method for creating a command parser that was contextually sensitive to user input. Although, at the time of writing, the responses from the parser aren't specifically user-friendly and are more direct, it demonstrates an effective first pass as to how this can/could work. This portion of the article attempts to detail how the parser works, from accepting the user input to parsing it and providing reaction mechanisms.

## Accepting User Input

Although at the time of writing modes haven't yet been implemented or enforced, when the program is in the ReadUserInput Mode, user input is accepted through the function Read-GfmUserCommandInput. This function serves several purposes:

* Because of how the Command Window is structured, the total number of characters that can be input needs to be restricted to the width of the Command Window - 2. This constraint means that the Read-Host cmdlet isn't an option. Read-GfmUserCommandInput leverages the ReadKey function from the RawUI class to get an individual character input from the user and react to it. This function is pretty well documented in terms of the algorithm and the concessions that were necessary to make when not using Read-Host (i.e. the Backspace key doesn't work correctly when Read-Host isn't being used).
* Qualifying key presses are recorded into a script variable UiCommandWindowCmdActual. This variable is used by the parser to hold the Command Phrase that the user has input regardless of its validity (the parser will make this decision, this function doesn't).
    * If the phrase the user provides exceeds the allowable length, the Command Phrase is accepted as-is and is by default assumed to be invalid. Legal phrases don't exceed this length.
* Once the user presses Enter key (or as was previously mentioned the Command Phrase length violates the length constraint), the parser is invoked by calling the Invoke-GfmCmdParser function.

## Parsing the Command Phrase

The Command Parser is encapsulated in the Invoke-GfmCmdParser function. The current iteration of the parser is far more simplistic than its predecessors in that it does little more than validating that the aforementioned UiCommandWindowCmdActual contains content, that it can be tokenized by using the whitespace character as the delimiter and using the total number of resulting tokens to decide how to call the appropriate function from the Command Dictionary.