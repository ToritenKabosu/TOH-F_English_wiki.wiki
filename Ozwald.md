# Ozwald
Faction: Impostor<br>
Replacement: Phantom<br>
![20A6C9~1](https://github.com/user-attachments/assets/e2d4cacb-1ed9-4ff3-81f9-914cf9f537e5)

## Overview
Single-clicking the kill button lets you "Connect" to a target.<br>
Connecting takes time; you must stay close to the target for the set number of seconds.<br>Also, double-clicking the kill button (pressing it twice quickly) performs a normal kill.<br>
And with the one-click button, you can use "Annihilation", which kills other players using the positions of the connected players as the base point.<br>
(Cause of death: Annihilated)<br>
Annihilation requires that at least 2 players are connected and that the distance between the connected players is within the set value.<br>
Also, the behavior of Annihilation changes depending on the number of connected players.<br>
If 2 players are connected, you can kill players within the set range of the straight line connecting the two.<br>
If 3 or more players are connected, a polygon is formed with the connected players as vertices,<br>
and players inside it can be killed.<br>
Depending on the settings, if Annihilation is not used for a certain number of turns, the connections break.<br>
Also, Annihilation can only be used once per turn.<br>

>Then, when Annihilation is used, the "ScarletChain" Add-on is granted to all players who were connected.<br>
Depending on the settings, an arrow pointing to Ozwald is shown on ScarletChain for the set number of seconds.<br>
ScarletChain is automatically removed after the meeting at the end of that turn.


## Ability
△ Connect/Kill<br>
　 Single-click the kill button and stay close to the target for the set number of seconds to connect to it.<br>
　 Double-click to perform a normal kill.<br>
◎ Annihilation<br>
　 Usable when 2 or more players are connected and the connected players are within the set range.<br>
With 2 players connected, anyone within the set range of the straight line connecting the two;<br>with 3 or more, all players inside the polygon formed with the connected players as corners are killed (Cause of death: Annihilated).<br>
### Settings
| Setting Name | (Min/Max/Step (Default)) | Description |
|----------|-----------------|-----------------------|
| Connect Cooldown (s) | 0/180/1 (30) | Kill cooldown and connect cooldown |
| Time Required to Connect (s) | 0/10/0.5 (3) |  |
| Required Distance to Connect (x) | 1.25/5/0.25 (1.75) |  |
| Max Number of Connectable Players (players) | 2/15/1 (4) |  |
| Can Connect Impostors | On/Off (Off) | ← This one seems buggy |
| Disconnect Connections After Several Turns Have Passed | On/Off |  |
| └ Required Number of Turns (days) | 1/8/1 (2) |  |
| Annihilation Cooldown (s) | 0/180/1 (40) | Annihilation cooldown |
| Number of Annihilation Uses (times) | 0/99/1 (2) |  |
| Exclude Self from Annihilation Targets | On/Off (On) |  |
| Exclude Impostors from Annihilation Targets | On/Off (Off) |  |
| Exclude Madmates from Annihilation Targets | On/Off (Off) |  |
| Annihilation Usable Range (x) | 0/10/0.5 (2) | The ability cannot be used unless the connected players are within this range |
| Annihilation Usable Range Increase per Connected Player (x) | 0.1/10/0.1 (0.2) |  |
| Annihilation Line Width When 2 Players Are Connected (x) | 0.1/1/0.1 (0.2) |  |
| Show Arrow to Ozwald When ScarletChain Is Discovered | On/Off (On) |  |
| └ ScarletChain Arrow Display Duration (s) | 0/30/0.1 (3) |  |

***
>By the way
"Annihilation" is read "senmetsu" in Japanese
