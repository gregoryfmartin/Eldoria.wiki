# Command Parser Grammar

For a variety of reasons, the grammar of the Command Parser in this game is highly simplified. Some of the more crucial reasons are highlighted below:

* Scope. This game isn't intended to be incredibly large and complex, so the grammar doesn't need to be expanded upon too deeply.
* Simplicity. Simple grammar is easy to learn for users and has the added benefit of being easily scalable should the desire arise.
* Technical. The space allotted for typing commands in is only eighteen (18) Buffer Cells in width. This doesn't leave a lot of room for complex phrase structures.

# Lexical Structure of Command Phrases

The Lexical Structure of a valid Command Phrase is as follows:

`[Leading Word] ([Noun] | [Noun])`

The Command Parser has the responsibility of validating that any Command Phrase the user enters adheres to this schema. The following properties are true about a Command Phrase regarding its Lexical Structure:

* At a minimum, the Leading Word is required. The Leading Word can be either a verb or a noun. Subsequent nouns are optional; more on this will be covered in the next property.
* Nouns that occur after the leading word imply different relationships to the Leading Word. For example, the Command Phrase "move north" implies that the noun "north" has a relationship with the verb "move". Command Phrases that are composed of two nouns typically imply a third-party relationship with the Player. For example, "use rope tree", while nonsensical to an extent, is a valid Command Phrase and implies that the Player will, if in their possession, use a rope from their inventory on a tree, if a tree exists on the current map tile.

These properties allow the Command Phrases to remain as close to natural language utterances in English while still honoring the constraints placed on them from within the context of the game engine.

# Command Phrase Execution Validity and Scope

Command Phrase Execution Validity is in part a function of the Command Phrase Execution Scope. Command Phrase Execution Scope is in part determined by the following factors:

* The Player's current coordinates on the current map. This aspect considers tile map properties of both the current map tile and adjacent ones. For example, movement into an adjacent map tile may be disallowed from an eastern direction but allowed from either a north, south, or west one. If the Player is on a map tile that's adjacent to such a tile and the player enters the Command Phrase "move east", this would constitute an invalid Command Phrase since it's outside the Command Phrase Execution Scope as dictated by the heuristics.
* The Object declared in the Command Phrase. Although this function isn't covered in this document for scope reasons, an Object has the final say if a Command Phrase is valid to execute against it and consequently to execute it if it is.

This leads to Leading Word Targets. These are either explicit (declaring an Object in the Command Phrase; this Object is the Leading Word Target) or implicit (Command Phrases that lack an Object Specifier imply their target to be the World Tile that the Player is in).

# Parser Responses

Responses from the parser are printed in two areas in the game play area: the Command Window in the Command History Tracker and in the Game Messages Window.

## Command History Tracker

Composing the four Buffer Cell Rows above the visual Divider Line in the Command Window is the Command History Tracker. Command Phrases that the user types into the Input Area will be stored here. The Command History Tracker will only keep the four most recent Command Phrases regardless of their validity. Command Phrases enter the Command History Tracker from the bottom and exit from the top.

The Command History Tracker will color-code entered Command Phrases based on their validity according to the Command Parser. If the Command Parser determines that an entered Command Phrase is valid, it will first insert the Command Phrase into the Command History Tracker with a green color and then act on the phrase. Conversely, if the Command Parser determines that an entered Command Phrase is invalid, it will first insert the Command Phrase into the Command History Tracker with a red color, then issue a message to the Game Messages Window to print an Invalid Command Phrase message. In newer versions of the code, this results in a satirical quasi-insult to the Player, polled at random from a list of predefined strings.

# Valid Specifiers

This section details a list of valid specifiers. Leading Word Specifiers are listed first, followed by a list of valid Object Specifiers. These lists lack consideration for Verb-Object relationships as they pertain to composing valid Command Phrases. A second listing will provide Verb-Object permutations that constitute valid Command Phrases.

Note also that the Command Parser permits abbreviations of most specifiers. For specifiers that support abbreviations, it will be called out in paratheses. Note also that specifiers, when input into the Command Parser, are case insensitive.

## Leading Word Specifiers

* Move (m)
* Enter (en)
* Exit (ex)
* Look (l)
* Examine (exa)
* Get (g)
* Take (t)
* Drop (d)
* Inventory (i)
* Use (u)
* Open (o) (CURRENTLY UNUSED)
* Status (sta)


Note the following Leading Word Specifiers are functionally equivalent (meaning, as it pertains to the implementation, that they call the same function with the same arguments):

* Enter
* Exit
* Get
* Take

## Object Specifiers

Note that there are far more Object Specifiers than there are Leading Word Specifiers, and that as of the time of writing, effective abbreviations for Object Specifiers don't exist simply because of the lexical complexity of doing so.

* Tree
* Ladder
* Rope
* Wall
* Stairs
* Pole
* Door
* Chest (CURRENTLY UNUSED)
* Box (CURRENTLY UNUSED)
* Crate (CURRENTLY UNUSED)
* Desk (CURRENTLY UNUSED)
* Drawer (CURRENTLY UNUSED)
* Mirror (CURRENTLY UNUSED)
* Table (CURRENTLY UNUSED)
* Lamp (CURRENTLY UNUSED)
* Curtain (CURRENTLY UNUSED)
* Blinds (CURRENTLY UNUSED)
* Window (CURRENTLY UNUSED)

## Valid Phrase Permutations

These general guidelines specify valid Phrase Permutations that could be used for the Command Parser. The benefit of changing over to this structure is that second-order Verbs can be namespaced, effectively allowing for further abbreviations.

* Move (m)
    * North (n)
    * South (s)
    * East (e)
    * West (w)
* Climb (cl) (CURRENTLY UNUSED)
    * Up (u) [Object] (Environment Object on Tile) (CURRENTLY UNUSED)
    * Down (d) [Object] (Environment Object on Tile) (CURRENTLY UNUSED)
* Examine (exa) [Object] (Inventory Item in Inventory)
* Get (g) [Object] (Inventory Item on Tile)
* Take (t) [Object] (Inventory Item on Tile)
* Drop (d) [Object] (Inventory Item in Inventory)
* Inventory (i) (Changes Game Mode to Inventory)
* Use (u) [Object] (Inventory Item in Inventory)
* Equip (eq) [Object] (Inventory Item in Inventory)
* Open (o) [Object] (Environment Object on Tile)

# Technical Implementation

Several attempts were made to determine the most effective method for creating a command parser that was contextually sensitive to user input. Although, at the time of writing, the responses from the parser aren't user-friendly and are more direct, it demonstrates an effective first pass as to how this can/could work. This portion of the article attempts to detail how the parser works, from accepting the user input to parsing it and providing reaction mechanisms.

## Accepting User Input

Eldoria will block for user input by using the CommandWindow's HandleInput method. This method relies on the [ReadKey](https://learn.microsoft.com/en-us/dotnet/api/system.management.automation.host.pshostrawuserinterface.readkey?view=powershellsdk-7.4.0) method from $(Get-Host).UI.RawUI (PSHostRawUserInterface). An initial call to this function is captured in a loop control variable that blocks for logic and successive ReadKey calls until either the Enter key is pressed or the maximum permissible length of a Command Phrase has been violated by the next key press.

Regarding the aforementioned logic, most of it is concerned with handling the Backspace key. Because of how ReadKey works, backspaces are handled manually to actually delete a character both from the screen and the character buffer that it would otherwise get placed into. Said character buffer is a string that represents the Command Phrase itself; it's built by individual characters typed in the Command Window. This method also ensures that the contents of the character buffer are converted to lowercase, regardless of how the characters appear in the Command Window.

One final aspect worth mentioning here is that in newer versions of the code, what used to be called the UiCommandWindowCmdActual variable is now a member of the CommandWindow class and has changed in both name and type. It's now called CommandActual and it's of the type ATString. This has more to do with how the commands are inserted into the Command History Tracker and for full coverage of the ANSI modifications afforded by using this construct.

## Parsing the Command Phrase

The Command Parser is encapsulated in the CommandWindow's InvokeCommandParser method. The current iteration of the parser is far more simplistic than its predecessors in that it does little more than validating that the aforementioned CommandActual's content, and that it can be tokenized by using the whitespace character as the delimiter and using the total number of resulting tokens to decide how to call the appropriate function from the Command Dictionary. Previous attempts used the following techniques:

* Individual String arrays were created for phrase positional context, but the issue here was the inability to define context with disparate arrays containing valid specifiers.
* Define valid specifiers as Strings and map them to ASCII-based Integer sums to render them as analogous to an Op-Code Matrix. Although this worked to an extent, especially in shoring up the weakness of the aforementioned context definition (sum of operator and first - and/or second - operands), the context definition was weak in the sense that it could be spoofed by simply devising a String whose sum of ASCII values equaled those defined in the Command Table, still leaving the possibility for nonsensical Command Phrases being valid (although this could go for great comedic effect, it's not really what I wanted to accomplish). Further, the only way the context was defined was by the sum of operator and operand(s), which itself was still ambiguous.

The current iteration does the following:

* A script variable called TheCommandTable exists as a Dictionary (Hash Table) with Strings as keys and ScriptBlock instances as values (this isn't explicit object declaration; PowerShell allows for ScriptBlock declaration with the curly braces - what other languages would usually call closures - {}).
    * The keys for the Dictionary are the "operands", or the Leading Word (first word only; Command Phrases that contain two words are handled a little differently). These keys map to ScriptBlocks.
    * The aforementioned ScriptBlocks accept either one or two parameters. This helps in determining which operators accept one or two operands. Regardless of the number of operands the operator accepts, the operands are handled through a hard-coded switch construct. Each switch construct has cases for valid clauses, and a default case for when there isn't a match (in this case, this would be considered an invalid argument for the operand). Operators that accept two operands follow the same pattern, except there's a nested switch construct for each outer switch construct case that matches all of the valid operators for the second position. These, by definition, are longer since this position in the Command Phrase is dealing with Object Specifiers of which there are many and their actions vary per object.
* InvokeCommandParser first checks to see if the CommandWindow's CommandActual's UserData property is empty or null and simply bails if so. If it isn't, an attempt is made to tokenize the string using the whitespace character as a delimiter. This will yield a String array with either 1, 2, or 3 elements (if there are more or less elements than these specific cases, the parser will throw an error to the Message Window and reset). The first element (0) of the array is used to filter an enumerator-led query on the CommandTable's root keys. If a match is found, then we have at least determined that there's a valid operator in the command string. The number of elements of this array (or its length) will be asserted in a switch construct. Because the CommandTable maps Strings to ScriptBlocks, each case leverages a permutation of the Invoke-Command cmdlet using the Value of the previous enumeration filter (the result is captured in a function-local variable). For arrays of length 1, the ScriptBlock is called without the ArgumentList parameter. The others use this parameter to pass the operands in for further processing.