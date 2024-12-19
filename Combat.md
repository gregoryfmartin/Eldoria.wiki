Eldoria's combat system has, unfortunately, been compared to a Pokemon-esque knock off. While, admittedly, in the earliest moments of the program's existence there were some hints of this for the sake of simplicity (combat engines are really hard to codify), that wasn't my intent. Regardless, let's review what the combat system is.

The combat system is a 1v1 match between the Player and the computer-controlled enemy character. Battles are composed of phases, and each phase has two turns: one dedicated to the Player and the other to the enemy. The flow and control of the combat system is done by the BattleManager class. The BattleManager class is essentially a Finite State Machine that executes certain logic based on its state, and each state is an expression of a potential control flow point in the combat system. Thus, the combat system will be discussed in these terms.

## Turn Increment

Pretty much the first thing that the BattleManager does is attempt to increment the Turn Counter. The combat system provides facilities for measuring how many turns have elapsed since a combat situation started. This allows for a combat failed constraint of too many turns having passed. If the Turn Limit has been violated by the Turn Counter, the BattleManager will transition state to Battle Lost. Otherwise, the Turn Counter simply increments and control is passed to the next state.

## Phase Ordering

Next the BattleManager attempts to determine which entity will act first between the Player and the enemy through effective speeds. Effective Speed is calculated by taking the base value of an Entity's Speed stat and adding to it the base value of the Luck stat multiplied by a random floating point number between 0.0 and 1.0. The winner of this contest is the one who has the highest number. This entity will have the first turn while the loser will have the second.

## Phase A Execution and Phase B Execution

Now the fun starts. The next two states are when the entities actually get to use Battle Actions against each other to inflict damage, stat augments, heals, etc. They're largely the same in terms of execution, however the differences arise depending on the entity you're dealing with.

For example, if the entity is the Player, the code will block for the return of the PlayerBattleActionWindow.HandleInput method. This allows the Player to select from their currently equipped Battle Actions an action to use and commit it with the Enter key. Alternatively, if the entity is the enemy, the Battle Action to use is polled randomly from the list of available Battle Actions the enemy has equipped (these are fixed and can't change). The weights on the randomness are artificial as the frequency of an action being chosen is more to do with its frequency in a "slot marble bag" than anything else. A randomly generated integer will, based on threshold, determine which action will be used.