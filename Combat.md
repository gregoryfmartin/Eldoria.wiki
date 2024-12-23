Eldoria's combat system has, unfortunately, been compared to a Pokemon-esque knock off. While, admittedly, in the earliest moments of the program's existence there were some hints of this for the sake of simplicity (combat engines are really hard to codify), that wasn't my intent. Regardless, let's review what the combat system is.

## Overview

The combat system is a 1v1 match between the Player and the computer-controlled enemy character. Battles are composed of phases, and each phase has two turns: one dedicated to the Player and the other to the enemy. The flow and control of the combat system is done by the BattleManager class. The BattleManager class is essentially a Finite State Machine that executes certain logic based on its state, and each state is an expression of a potential control flow point in the combat system. Thus, the combat system will be discussed in these terms. First we need to discuss the basic blocks that facilitate combat.

## Stats

Stats are the core of measuring anything at all about any given entity in the combat engine. Common and obvious examples of these would include hit points, magic points, attack rating, defense rating, etc. These are codified in Eldoria via the StatId enumeration. Their meaning comes elsewhere in the form of a BattleEntityProperty, and more on this construct will be addressed later.

## Action Slots

Any entity has up to four Action Slots, canonized rather creatively, as A, B, C, and D. These are codified in Eldoria via the ActionSlot enumeration. Battle Action instances can be "equipped" to a slot with the Player, and with any given enemy entity, they're hard-coded and can't change.

## Battle Action Result Type

When any given Battle Action is executed, the flow of logic in them dictates a return of some kind. The returns from these functions, however, are complex by nature and require a corresponding definition. The BattleActionResultType enumeration lays the foundation for this.

## Adornments

These are simply pairs of various Unicode characters with colors that are used to visually enhance the display of Battle Actions/Entities relative to their Affinities.

## Affinity LUT

A pre-calculated scalar matrix that helps to reduce complexity in later parts of the code. The values here range from -0.75 to 1.75.

## Battle Entity Properties

These constructs provide a mechanism for encapsulating what on the surface seems to be a simple integer but is instead a collection of integers with logic. These are intended to be paired on a 1:1 relationship with a map of StatId instances for any given entity. In other words, to give an entity meaning with the HitPoints StatId, it must be paired with an instance of BattleEntityProperty; as you'll see later, this occurs with a Hashtable member in the Battle Entity class named Stats.

Battle Entity Properties provide a means of having simply a min/max for a specific stat (i.e. "base" hit points is the current working value while "max" hit points is the current ceiling where the value of "base" can't exceed in the absence of an augment), but they also facilitate temporal change tracking and application. That's a fancy way of saying that there are members here that allow for temporary augments to the stats based on ailments/buffs that could be applied in due course of combat. These augments are turn-based in duration; none are permanent and will always reset at the conclusion of a battle. Because of this, they also provide their own means to increment/decrement either the base or max values; these methods can be a little odd to use from the outset, and even I hate them to an extent, but I never got around to changing the logic, or lack thereof, and just rolled with it (i.e. the decrement functions are required to have a negative integer despite the arithmetic).

## Battle Entities

At the risk of being somewhat trite, Eldoria uses the entity nomenclature. This is, in no way, a proper entity engine, so calm down. The Battle Entity class is the base class for, primarily, the Battle Engine, but really for any in-game analog for humans/monsters. This class features some obvious members like Name, Name Draw Color, and Can Act, but it has some that may not be so obvious for one reason or another.

* Stats, as was mentioned earlier, is a Hashtable that marries a StatId instance to a BattleEntityProperty instance. This is how statistics are established.
* ActionListing is a Hashtable that marries an ActionSlot instance to a BattleAction instance. This is the foundation for "equippable" actions.
* SpoilsEffect is a ScriptBlock that gets called when, specifically, an enemy entity is defeated by the Player. Although the Player has this member by virtue of inheritance, it's only intended to be used by enemy entities.
* ActionMarbleBag is the array that helps to determine the frequency of a specific BattleAction being used within the context of the "AI". The set size is intended to be 10, although this is subject to change.
* NameDrawColor, while seemingly self explanatory, facilitates the ability to dynamically change the color the entity's name is draw to the screen with. This is visually useful for implying status ailments like poison.

## Enemy Battle Entity

The EnemyBattleEntity class is a specialization of the BattleEntity class intended to be used for entities that would be computer-controlled in combat situations. They provide the following additions to the base class:

* Image; This is an instance of the EnemyEntityImage class. The concept of these "images" are covered in the [TUI](https://github.com/gregoryfmartin/Eldoria/wiki/Not%E2%80%90TUI) section so they won't be covered again here, but this is the "image" that's used in the Enemy Image Window in the Battle Screen.
* SpoilsGold; How much gold, if any, is given to the Player when they win a battle.
* SpoilsItems; A collection of MapTileObjects that are given to the Player when they win a battle. This can be empty.
* A default ScriptBlock assigned to the SpoilsEffect member. It notifies the Battle Status Message Window of the spoils and actually adds the gold/items, if applicable, to the Player's gold/inventory respectively.

## Player

Like the Enemy Battle Entity, the Player is a specialization of the BattleEntity class. Obviously, it's the Player-controlled entity and is their in-game representation. Given that purpose, quite a bit of functionality is appended here. The Player class provides their own MapTileObject inventory (this is intended to be the "item" inventory), a BattleAction inventory (holds all of the possible BattleActions that the Player could equip), current gold, a target-of filter for item use, and methods for moving around in the current Map (these methods in particular likely shouldn't be here, but I'm not willing to move them at this point).

## Battle Actions and Not-Math Math

Before I continue any further, be forewarned that I'm not a mathematician, like at all. I don't claim that anything I've done here is mathematically sound. They're more like intuitions from an ill-equipped mind.

BattleActions form the basis for describing actions that entities can use in battle against each other. In their simplest terms, a BattleAction marries a specific ScriptBlock used to calculate damage with some niceities like user-friendly descriptions, MP cost (if applicable), base effect value, and an inherent failure rate which precludes the accuracy calculation. BattleActions also blend in a concept called Affinities. These serve as the basis for a rock-paper-scissor subsystem to enhance the combat. The Affinities apply not just to BattleActions but also to Entities. So BattleActions whose Affinity are of a type that are strong against a target Entity's Affinity, that means the base damage of the BattleAction receives a positive multiplier. In contrast, the opposite can occur when a BattleAction's Affinity is against an enemy whose inherent Affinity is strong against it.

The aforementioned ScriptBlock is called BaCalc and is where all of the damage calculation takes place regarding a BattleAction's efficacy. In modern versions of the code base, BaCalc is a condensation of what was multiple ScriptBlocks that all did the same thing but catered to subtle differences in Affinities. The scalars were migrated to a lookup table and this allowed for the consolidation. The general flow of the BaCalc algorithm is as follows:

1. If the BattleAction requires Magic Points to use, its MP Cost value is compared against the Entity's Magic Points Base. If the latter is greater than or equal to the former, the CanExecute flag is set. Otherwise, it's left unset. Additionally, a ReduceSelfMp flag is set. If the BattleAction has no MP Cost, the CanExecute flag is set.
2. If the CanExecute flag has been set, a check is made to see if the ReduceSelfMp flag has been set. If it is, a call to the Magic Point Stat's DecrementBase method is made to actually decrement the Magic Points by the value of MP Cost. The appropriate Entity Status Window's MpDrawDirty flag is set so that it'll refresh on the next call to Draw.
3. The function then attempts to determine if the action can execute relative to the inherent failure rate by generating a random number between 0.0 and 1.0. If this value is greater than the Chance value of the BattleAction, the attack is considered failed. This branch returns a BattleActionResult to the caller with the appropriate failed status.
4. Next, the function calculates the evasion factor. The evasion factor is a function principally of the target's Speed with some additional calculations. A random factor between 0 and 100 is used to determine if the evasion is successful. If it is, then a BattleActionResult is returned to the caller that contains an Attack Missed code.
5. Effective Damage is calculated next, starting with the first phase. The calculation for this is as follows: Round(Abs(BattleAction.EffectValue * (Self.Attack.Base - Target.Defense.Base) * (1 + (Self.Luck.Base - Target.Luck.Base)))) * Random(0.07, 0.15).
6. The second phase of the Effective Damage is calculated. This phase involves determining if a critical and/or affinity scalar is to be applied. For the critical scalar, a random number between 1 and 1000 is generated. If that number is less than or equal to the entities Luck Base value, then a critical hit is achieved and it applies a scalar of 1.5. Otherwise it remains at 1.0. The affinity scalar is determined by using a lookup table using first the BattleAction's Affinity and next the Target's Affinity.
7. The Final Damage is calculated to be the Effective Damage multiplied by both the critical and affinity scalars.
8. The Final Damage is applied to the target entity, and the result of this application is reported to the Battle Manager by way of a BattleActionResultType.

### Battle Action Types and Battle Action Result Types

## Battle Manager

### Turn Increment

Pretty much the first thing that the BattleManager does is attempt to increment the Turn Counter. The combat system provides facilities for measuring how many turns have elapsed since a combat situation started. This allows for a combat failed constraint of too many turns having passed. If the Turn Limit has been violated by the Turn Counter, the BattleManager will transition state to Battle Lost. Otherwise, the Turn Counter simply increments and control is passed to the next state.

### Phase Ordering

Next the BattleManager attempts to determine which entity will act first between the Player and the enemy through effective speeds. Effective Speed is calculated by taking the base value of an Entity's Speed stat and adding to it the base value of the Luck stat multiplied by a random floating point number between 0.0 and 1.0. The winner of this contest is the one who has the highest number. This entity will have the first turn while the loser will have the second.

### Phase A Execution and Phase B Execution

Now the fun starts. The next two states are when the entities actually get to use Battle Actions against each other to inflict damage, stat augments, heals, etc. They're largely the same in terms of execution, however the differences arise depending on the entity you're dealing with.

To start, each of these states will check the current value of the base member of each Entity's Hit Points is less than or equal to zero. If so, the state transitions immediately to the Calculation state and doesn't proceed further in processing here.

For example, if the entity is the Player, the code will block for the return of the PlayerBattleActionWindow.HandleInput method. This allows the Player to select from their currently equipped Battle Actions an action to use and commit it with the Enter key. Alternatively, if the entity is the enemy, the Battle Action to use is polled randomly from the list of available Battle Actions the enemy has equipped (these are fixed and can't change). The weights on the randomness are artificial as the frequency of an action being chosen is more to do with its frequency in a "slot marble bag" than anything else; a poor man's basic expression of probability made reality. A randomly generated integer will, based on threshold, determine which action will be used.

Regardless of the entity that executes, the result of the Battle Action's execution is captured and analyzed afterward. Questions like was the attack successful or not, did the attack trigger a critical hit, was there an affinity bonus, or did the attack fail for a variety of reasons, are all addressed, and feedback is provided to the Player in the Battle Status Message Window. The Affinity of the attack also dictates some of the feedback for the Player.

Closing out the state is an integrity check on any active Status Augments. Regardless of which kind, Status Augments are temporary and only last for a set number of turns; they also don't survive the end of an encounter.

### Calculation

This state, at the risk of being somewhat redundant, this state attempts to determine if the Player entity has won or lost the battle. It does this by independently querying the base value of the Hit Points Stat and testing if it's less than or equal to zero. Next, it tries to figure out which entity this actually is. If it's the enemy, the battle is won and the state transitions to the BattleWon state. Otherwise, it transitions to the BattleLost state.

### Battle Won

This state is pretty straightforward. It'll do the following things:

* Stop the Battle BGM from playing.
* Write a win message to the Battle Status Message Window
* Invokes the Spoils Effect to grant the Player spoils from battle, if there are any.
* Waits for the user to press Enter, then transitions the global game state back to the previous one.

### Battle Lost

This too is straightforward:

* Stop the Battle BGM from playing.
* Write the Battle Lost message to the Battle Status Message Window.
* Play a battle lost jingle.
* Exit the program.

This is likely not the most elegant process for handling this state, but the code isn't in a "production" state anyway, so it's not important right now.

## Battles and Maps

Entry into the battle system occurs from Maps, specifically MapTiles. Individual MapTile instances can declare their intention to permit battle on them, and if so, what the frequency of an encounter occurring on them is. Because of how Eldoria functions, each time the Player moves between MapTiles, if the target MapTile permits battle, a random number between 0.0 and 1.0 is generated. If this number is greater than the defined EncounterRate, the following occurs (this is defined in the MapTile's BattleStep method):

1. The CurrentEnemy holder is redefined to a an instance of an enemy that's valid within the region defined in the MapTile. The exact mechanism for doing this will be described in detail after this summary.
2. The BufferManager is instructed to grab the current buffer contents and store them in the A slot.
3. The PreviousGlobalGameState is set to the current state.
4. The current state is set to the BattleScreen state.

This is enough to setup and trigger the Battle Manager to start a combat sequence.

### Regions and Random Enemy Instantiation

Regions, more specifically "region codes", are a dual purpose mechanism. The first, although not yet completely implemented in code, is intended to serve as a geographic control for determining which kinds of Scene Images could be used in any given MapTile. They should have a relationship with adjacent tiles, perhaps in a dithering-style for intersecting regions. The second, and more relevant to the combat system, is to be a key for a Hashtable for a value that's an array of strings (this is called the BattleEncounterRegionTable). The strings in this array are required to be the names of EnemyBattleEntity specializations. They're used in the MapTile BattleStep method. PowerShell has a cmdlet called New-Object that accepts as one of the options a string that corresponds to a class name. This option is given a random string from the array in the region code key to instantiate a new random enemy each time a battle starts.

