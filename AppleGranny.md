# AppleGranny
Faction: Impostor<br>
Replacement: Phantom<br>
![20A6C9~1](https://github.com/user-attachments/assets/9e6b7ee2-ccec-47b9-89b5-664bfdb89501)

## Overview
Single-clicking the kill button (a normal click) hands a "Poisoned Apple" to the kill target.<br>
Double-clicking the kill button (pressing it twice in a row) performs a normal kill.<br>
During the meeting of the turn in which an apple was handed out, a log reading "Granny gave an apple to someone..." is displayed.<br>
With the One-Click Button, players who have been handed an apple can be killed instantly (Death reason: Poison)<br>
Also, if Corrode is not used for at least the configured number of turns after handing out an apple, the Granny self-destructs. (Death reason: Suicide)<br>

## Abilities
△ Give<br>
  Activated by a single click of the kill button.<br>
  Hands an apple to the kill target when the ability is used.<br>
  Players who have been given an apple receive a ⦿ mark, visible only from your own perspective.<br>
◎ Corrode<br>
  Kills all players who have been given an apple all at once (Death reason: Poison).<br>

### Settings
| Setting Name                                     | (Min/Max/Step (Default)) | Description                                                      |
|-------------------------------------------|-|------------------------------------------------------|
| Kill Cooldown | 0/180/0.5 (40) | Kill cooldown and apple-giving cooldown |
| Corrode Cooldown | 0/180/1 (60) | Corrode cooldown |
| Max Uses of Give per Round | 1/20/1 (3) | Maximum number of apples that can be handed out per turn |
| Max Uses of Corrode per Game | 1/20/1 (2) | Maximum number of apples that can be handed out per game |
| Max Uses of Corrode per Round | 1/20/1 (1) | Maximum number of times Corrode can be used per game |
| Rounds until self-destruction if Corrode button is not used | 0/8/1 (3) | Number of turns until suicide if Corrode is not used |
| If Max Uses Reached, Single-Click Kill Becomes Available | On/Off (On) | Once you have handed out all apples you hold,<br>whether a single click of the kill button performs a kill |
