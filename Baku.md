# Baku
Faction: Crewmate<br>
Replacement: Crewmate<br>
![image](https://github.com/user-attachments/assets/e6610463-f03a-48ac-b21b-0f70c9a64d1d)

## Overview
When using the Pet button, if someone is killed during the set time, Baku dies without leaving a body (the death reason becomes Nightmare Eaten).<br>
The killed target then teleports to the location where Baku spawned that turn.<br>
Also, depending on settings, the killer can see the target's position via an arrow.<br>
If multiple kills happen at the same time, a normal kill takes priority; if they are all normal kills, it is decided randomly.<br>
## Ability
♪ Nightmare Eating (activates on petting)<br>
  If a player is killed within the set number of seconds after pressing the Pet button, you die without leaving a body.<br>
  The kill target player warps to Baku's spawn position.
## Marks
| Mark | Overview |
|-------|------|
| {number} | Current Nightmare Eating cooldown |
### Settings
| Setting Name | (Min/Max/Step (Default)) | Overview |
|--------|-|-----|
| Cooldown (s) | 0/180/1 (20) | Cooldown for the "Nightmare Eating" ability |
| Duration of Nightmare Eating (s) | 0/30/0.1 (10) | Duration of the "Nightmare Eating" ability |
| Maximum Skill Usage per Game (times) | (3) | Maximum number of uses of the "Nightmare Eating" ability |
| Maximum Skill Usage per Round (times) | (1) | Maximum number of uses of the "Nightmare Eating" ability per round |
| Tasks required to use ability | On/Off (On) | Whether completing tasks is required<br>to use the "Nightmare Eating" ability |
| ┗ Number of required tasks | 1/99/1 (5) | Number of tasks that must be completed |
| Can apply to non-default kills | On/Off (Off) | Whether the "Nightmare Eating" ability can also trigger on kills other than normal kills |
| After using ability, <br>show kill target's position to killer with arrow | On/Off (Off) | After dying via the "Nightmare Eating" ability,<br>whether the killer can learn the kill target's position via an arrow |
| ┗ Also shown to players on the killer's team | On/Off (Off) | Whether players on the killer's team can also learn it |
| Reset killer's kill cooldown | On/Off (On) | After dying via the "Nightmare Eating" ability,<br>whether the killer's kill cooldown is reset |
| ┣ Can only kill the target | On/Off (Off) | Whether kills other than the killer's kill target are blocked |
| ┗ Set kill cooldown | On/Off (Off) | Whether the kill cooldown is reset to the set value |
| ┗ Kill cooldown after reset (s) | 0/180/1 (30) |  |
| Kill target cannot call meetings | On/Off (On) | After dying via the "Nightmare Eating" ability,<br>whether the kill target is blocked from calling meetings |

### Notes
- If a kill occurs while multiple Bakus have their ability active, <br>one of them is randomly chosen as the scapegoat. <br>
┗ However, the ability usage of all Bakus is reset.
