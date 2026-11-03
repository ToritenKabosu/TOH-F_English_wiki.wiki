# Jellyfish
Faction: Neutral<br>
Replacement: Phantom<br>
Count: Jellyfish
![image](https://github.com/user-attachments/assets/31952418-e759-46d0-add8-13d4bde84b97)

## Overview
Pressing the kill button lets you prey on the target.<br>
During predation, both the Jellyfish and its prey are immobilized, and after the set number of seconds the prey dies without leaving a corpse.<br>
If a meeting starts during predation, the predation is interrupted.

## Ability
△ Predation<br>
　 Pressing the kill button latches onto the kill target, and after the set number of seconds you can kill them without leaving a corpse.<br>

## Settings
| Setting Name                                     | (Setting/Default) | Description                                                 |
|-------------------------------------------|-|------------------------------------------------------|
| Victory Priority                                | 0/50/1 (2) |
| Predation Cooldown (s)                           | 5/180/1 (35) |
| Predation Duration (s)                          | 1/60/1 (10) |
| Required Devour Count for Win (times)                        | 1/15/1 (4) | Reaching it grants an immediate solo victory. |
| Can Use Vents                            | On/Off (On) | |
| Can Use Sabotage                   | On/Off (Off) |
| Trigger a Self-Report When Eating Bait | On/Off (On) | Also applies to InSender and similar roles |
| Grant Add-ons | On/Off (On) | Lighting and Moon are enabled<br>For details, see the [Grant Add-ons](https://github.com/KYmario/TownOfHost-K/wiki/属性を付与する) settings |

## Victory Conditions
The Jellyfish wins if any of the following is met.<br>

1. The number of other killers is 0, and the number of Jellyfish is greater than or equal to the number of harmless players<br>
2. The predation count is at least the set number<br>
