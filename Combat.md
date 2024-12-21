Eldoria's combat system has, unfortunately, been compared to a Pokemon-esque knock off. While, admittedly, in the earliest moments of the program's existence there were some hints of this for the sake of simplicity (combat engines are really hard to codify), that wasn't my intent. Regardless, let's review what the combat system is.

## Overview

The combat system is a 1v1 match between the Player and the computer-controlled enemy character. Battles are composed of phases, and each phase has two turns: one dedicated to the Player and the other to the enemy. The flow and control of the combat system is done by the BattleManager class. The BattleManager class is essentially a Finite State Machine that executes certain logic based on its state, and each state is an expression of a potential control flow point in the combat system. Thus, the combat system will be discussed in these terms.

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

## Battle Actions and Not-Math Math

Before I continue any further, be forewarned that I'm not a mathematician, like at all. I don't claim that anything I've done here is mathematically sound. They're more like intuitions from an ill-equipped mind.

BattleActions form the basis for describing actions that entities can use in battle against each other. In their simplest terms, a BattleAction marries a specific ScriptBlock used to calculate damage with some niceities like user-friendly descriptions, MP cost (if applicable), base effect value, and an inherent failure rate which precludes the accuracy calculation. BattleActions also blend in a concept called Affinities. These serve as the basis for a rock-paper-scissor subsystem to enhance the combat. The Affinities apply not just to BattleActions but also to Entities. So BattleActions whose Affinity are of a type that are strong against a target Entity's Affinity, that means the base damage of the BattleAction receives a positive multiplier. In contrast, the opposite can occur when a BattleAction's Affinity is against an enemy whose inherent Affinity is strong against it.

The aforementioned ScriptBlock is called BaCalc and is where all of the damage calculation takes place regarding a BattleAction's efficacy. In modern versions of the code base, BaCalc is a condensation of what was multiple ScriptBlocks that all did the same thing but catered to subtle differences in Affinities. The scalars were migrated to a lookup table and this allowed for the consolidation. The general flow of the BaCalc algorithm is as follows:

1. If the BattleAction requires Magic Points to use, its MP Cost value is compared against the Entity's Magic Points Base. If the latter is greater than or equal to the former, the CanExecute flag is set. Otherwise, it's left unset. Additionally, a ReduceSelfMp flag is set. If the BattleAction has no MP Cost, the CanExecute flag is set.
2. If the CanExecute flag has been set, a check is made to see if the ReduceSelfMp flag has been set. If it is, a call to the Magic Point Stat's DecrementBase method is made to actually decrement the Magic Points by the value of MP Cost. The appropriate Entity Status Window's MpDrawDirty flag is set so that it'll refresh on the next call to Draw.
3. The function then attempts to determine if the action can execute relative to the inherent failure rate by generating a random number between 0.0 and 1.0. If this value is greater than the Chance value of the BattleAction, the attack is considered failed. This branch returns a BattleActionResult to the caller with the appropriate failed status.
4. Next, the function calculates the evasion factor. The evasion factor is a function of the target's Speed.