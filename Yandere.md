# Yandere
Faction: Neutral<br>
Replacement: Impostor<br>
Count: Yandere
![image](https://github.com/user-attachments/assets/5c49f004-b339-4e74-8d64-12b0cacbc995)
## Overview
Ported from [ExtremeRoles](https://github.com/yukieiji/ExtremeRoles/)<br><br>
At the start of the game, a random player is decided as the Yandere's "Crush".<br>
Players who stay within the set distance of the "Crush" for the set number of seconds are registered as "Obstacles".<br>
When an "Obstacle" is registered, the Yandere sees a kill flash and gains the ability to kill.<br>
However, the Yandere cannot kill the "Crush".<br>
When there are no "Obstacles", the kill cooldown becomes 255 seconds and the ability to kill is lost.<br>Killing a player registered as an "Obstacle" reduces the kill cooldown by the set number of seconds, while killing any other player increases it by the set number of seconds.<br>
These kill cooldown changes reset when a meeting starts.<br>If the "Crush" dies, the Yandere enters a "Rampage" state.<br>
Also, even if no "Obstacles" exist and none are added for the set number of seconds, the Yandere enters a "Rampage" state from after the next meeting until the start of the meeting after that.<br>
A Yandere in the "Rampage" state always has the ability to kill.<br>
If the "Show arrow pointing to Crush" setting is on, the arrow to the "Crush" is displayed in the same color as the Yandere.<br>
If the "Show arrow pointing to Obstacle" setting is on, arrows to "Obstacles" are displayed in red.<br>
## Ability
★ Obstacle Found!<br>
　 When a player stays near the Crush for the set number of seconds, the Yandere registers that player as an Obstacle.<br>

(★ I wonder where that person is...)<br>
 　 Can be toggled in the settings. The Crush's position is shown with an arrow.<br>

(★ I hate everything)<br>
 　 Can be toggled in the settings. Obstacles' positions are shown with arrows.<br>

★ Rampage<br>
　 If either or both of the following are met, the Yandere enters the Rampage state and always has the ability to kill.<br>
　 However, the "Crush" cannot be killed.<br>
　 ① When the Obstacles are gone and the set time has passed<br>
　 ② When the Crush dies<br>

★ What have I done...?<br>
　 The Rampage state is lifted at the meeting after the next one after the Obstacles are gone, and the ability to kill is sealed again.<br>

## Settings

| Setting Name                             | (Min/Max/Step (Default))        | Description                                                 |
|--------------------------------------------|---|---------------------------------------------------|
| Win Priority | 0/50/1 (10) |  |
| Has an alternative vision setting | On/Off (Off) |  |
| Vision (x) | 0.1/9.9/0.1 (3) |  |
| Grant Moon | On/Off (On) | You will no longer be affected by Lights. |  |
| Kill cooldown reduction when killing an Obstacle | 0.1/60/0.1 (5) |  |
| Kill cooldown penalty when killing non-Obstacle | 0.1/60/0.1 (5) |  |
| Distance from Crush to register as Obstacle (x) | 0.1/9.9/0.1 (2) |  |
| Time required to register as Obstacle (s) | 0/20/1 (5) |
| Time until Rampage after losing all Obstacles (s) | 0/180/5 (100) |
| Show arrow pointing to Crush | On/Off (On) |  |
| Show arrow pointing to Obstacle | On/Off (On) |  |
| Kill cooldown when Obstacle count changes from 0 to 1 (s) | 5/180/1 (35) |
| Can Vent | On/Off (Off) |
## Victory Conditions
1. You are alive<br>
2. Your "Crush" is alive<br>
3. All Impostors and kill-capable teams other than your "Crush" have been wiped out<br>
4. All survivors are either on the same team or are your "Crush"<br> 
If all of these are met, you win together with your "Crush" (coexistence win).<br>

Also, if only two survivors remain, including Yandere, and the other survivor is a harmless player with no killing ability, you win alone.<br>

***
#### ☆Other Specifications<br>
- Lovers are not assigned to this role.<br>
- If Madonna confesses, the Yandere normally refuses.<br>
　 ┗ However, if the other player is an Obstacle, the Yandere kills them. (Cause of death: Kill)<br>
- Even if you kill Schrodinger's Cat/Bakeneko, you do not join their team, and the kill pierces.<br>
