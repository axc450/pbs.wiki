The scripts are run every time you are prompted to choose an ability in a pet battle.
Instead of choosing an ability, the script will run, from top to bottom, and an ability will be selected. Each script action should go on its own line.

# Actions
Script actions will cause something to happen - usually this is selecting an ability, but support is also provided for passing, forfeiting, swapping pets and more. For a full list of actions and action details, see [API Actions](./API#actions).

A simple script containing an action could look like this:
```
ability(Moonfire)
```
This script will select and use the ability "Moonfire" every time. If the ability cannot be used (eg its on cooldown) then the line will be skipped. As there are no other lines, we have reached the end of the script and therefore nothing else will happen - you will have to manually choose an ability to use!

Lets improve the script:
```
ability(Moonfire)
ability(#1)
```
Now the script contains 2 actions, the first one will be attempted first. If this fails, the script moves on to the next line. In English, the above is "Use Moonfire if possible, else use the ability in the first slot". The first ability for most pets is usually one that can always be used, so having the line `ability(#1)` as the last line in a script can be really helpful!

# Selectors
Some actions require selectors. These give more information to the action so it can make a choice correctly. In the above script, the actions are both `ability` with one having a name selector "Moonfire" and the other having a position selector "#1". If you were just to write `ability` in a script, it would know to use an ability, but not which one! An example of an action that does not require a selector is `catch` which attempts to catch the enemy pet.

List of selectors:
- `Name` - Name of an ability, pet, aura or weather
- `ID` - ID of an ability, pet, aura or weather
- `Position` - Position of an ability or pet
- `next` - Used by `change` to change to the next pet in the lineup

While one selector is enough, combining them is possible using a colon (`:`):
```
ability(Moonfire:595)
ability(#1)
```
You might want to do this if you plan to share your scripts. The action `ability(Moonfire)` will not work for other game language clients as it will be called something different in those clients! Using the ID is a safer option however it might make it harder to make edits. We recommend using both the name and ID as this is guaranteed to work in any game client, and makes it clear what ability is actually being used.

# Conditions
The most powerful part of the addon is the condition system. This allows you to perform actions based on if a certain condition is met. There are 2 methods of writing conditions.

## Simple Conditions
Simple conditions apply to one action, and can be used with the following syntax:
```
action [condition]
```
Lets implement a simple condition into our script:
```
ability(Moonfire:595) [weather != Moonlight]
ability(#1)
```
Now, Moonfire will only be cast when the battle weather is not Moonlight. Even is Moonfire is available it will never be cast until the condition is true.

## Multiline Conditions
Sometimes, you may want to perform multiple actions with the same condition:
```
ability(Moonfire:595) [weather != Moonlight]
ability(#2) [weather != Moonlight]
standby [weather != Moonlight]
ability(#1)
```
To make this easier to read and to avoid the duplication of the condition, you can rewrite the above into a multiline condition:
```
if [weather != Moonlight]
    ability(Moonfire:595)
    ability(#2)
    standby
endif
ability(#1)
```
Now the condition is checked once, and the inside block is executed only if the condition is true, else it skips straight to the `endif` and continues from there. The tabbing is not required but improves the readability of the script.