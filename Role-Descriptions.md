# Role Descriptions

## Allied units
### Assassin
#### Action
When selected, the Assassin will try to kill their target.
#### Restrictions
The Assassin cannot kill the Mastermind, Android, or Sleeper.

### Convoy
#### Action
When selected, the Convoy will protect their target from death. If their target is attacked, the Convoy sacrifices themself in order to save their target.
#### Special Interactions
The Convoy can protect themself. In this case, if the Convoy is attacked, both the Convoy and their attacker will die.

### Hacker
#### Action
When selected, the Hacker will gather information about their target. In general, the information relayed by the Hacker will indicate whether their target is an enemy unit or not.
#### Special Interactions
1. If their target is the Android, the Hacker will report that it's the Android, specifically.
2. If their target is the Mastermind, the Hacker will falsely report that they are not an enemy.
3. If their target was framed by the Fabricator that round, the Hacker will falsely report that they are an enemy.

### Interrogator
#### Action
When selected, the Interrogator will gather information about their target. In general, the Interrogator will identify one of 2 or 3 possible roles that their target might be. 
#### Special Interactions
If their target was framed by the Fabricator that round, the Interrogator will not be able to identify their target's role but will indicate that their target was framed.

### Marshal
#### Action
When selected, the Marshal will role-block their target, preventing them from performing their normal action that round. While blocked by the Marshal, their target cannot be attacked.
#### Special Interactions
The Android is not affected by the Marshal. If the Marshal targets the Android, the Android will kill the Marshal. The same is true for the Mastermind if the Drudge is dead.

### Medic
#### Action
When selected, the Medic will protect their target from death. Unlike the Convoy, the Medic will not die if their target is attacked.
#### Restrictions
The Medic cannot protect themself.

### Sentry
#### Action
When selected, the Sentry will watch another agent's quarters and report who visits the agent that round.
#### Notes
With the exception of the Hacker, every unit's action requires visiting their target.

### Swallow/Raven
#### Action
When selected, the Swallow or Raven will role-block their target, preventing them from performing their normal action that round. While blocked by the Swallow or Raven, their target cannot be attacked.
#### Special Interactions
The Android is not affected by the Swallow or Raven. If the Swallow or Raven targets the Android, the Android will kill them. The same is true for the Mastermind if the Drudge is dead.
#### Name Difference
"Swallow" is the name given to a female unit. "Raven" is the name given to a male unit.

## Enemy units
### Android
#### Action
The Android kills its target.
#### Frequency
The Android acts almost every round.
#### Target Selection
The Android selects a random target but other than themself or the Mastermind.
#### Special Interactions
1. The Android is immune to being role-blocked. If the Android is targeted by the Marshal, Swallow, or Raven, the Android will change their target and kill the unit targeting them.
2. If the Hacker investigates the Android, the Android will be identified.

### Drudge
#### Action
The Drudge kills its target.
#### Frequency
The Drudge acts every round.
#### Target Selection
The Drudge selects a random Allied target.

### Fabricator
#### Action
The Fabricator frames its target, causing the Hacker to misidentify them as an Enemy.
#### Frequency
The Fabricator acts every round.
#### Target Selection
The Fabricator selects a random non-Enemy target, with a bias toward selecting the Sleeper. The Fabricator will not select the same target as the Drudge or the Mastermind.

### Mastermind
#### Action
The Mastermind kills its target.
#### Frequency
If the Drudge is still alive, the Mastermind does not act. If the Drudge is dead, the Mastermind acts most rounds.
#### Target Selection
If the Drudge died before they were able to kill their target, the Mastermind takes the Drudge's target. Otherwise, the Mastermind selects a random Allied target.
#### Special Interactions
1. If the Drudge is dead, the Mastermind is immune to being role-blocked. If the Mastermind is targeted by the Marshal, Swallow, or Raven while the Drudge is dead, the Mastermind will will change their target and kill the unit targeting them. If the Drudge is alive, the Mastermind allows themself to be role-blocked.
2. The Mastermind appears to be a non-Enemy unit when investigated by the Hacker.

### Saboteur
#### Action
The Saboteur role-blocks their target, preventing them from performing their normal action that round. Unlike the Marshal and Swallow/Raven, the Saboteur does **not** protect their target from death.
#### Frequency
The Saboteur acts every round.
#### Target Selection
The Saboteur selects a random Allied target.

## Neutral units
### Cut-out
#### Action
The Cut-out harmlessly visits one agent each round.
#### Frequency
The Cut-out acts every round.
#### Target Selection
The Cut-out selects a random target other than themself.

### Sleeper
#### Action
The Sleeper does not act during the Action phase.
#### Special Interactions
If the Sleeper is executed, they will kill a random Allied unit.