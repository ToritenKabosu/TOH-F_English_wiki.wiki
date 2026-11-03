# Parasite
Faction: Impostor<br>
Replacement: Phantom → Crewmate<br>
![image](https://github.com/user-attachments/assets/23eb2bbd-a8ac-43d6-9b1b-1f9148935fd6)
## Overview
Using the One-Click Button starts parasitizing the current kill target.<br>
One meeting must pass for the parasitism to complete.<br><br>
However, in the meeting after the parasitism begins, all players are notified that the Parasite has started parasitizing.<br>
Also, if the Parasite is ejected, the parasitism is interrupted.<br>
If the parasitization target is ejected during the parasitism, the Parasite follows in death.<br><br>
When the parasitism completes, the target's role changes to [[Hijack Imposter]], and the Parasite's replacement role changes to a pure Crewmate.<br>
The Parasite and the [[Hijack Imposter]] can see each other.<br>
Also, the Parasite receives tasks after parasitizing, and when the task completion rate exceeds a set value, one random Buff Add-on is granted to the [[Hijack Imposter]].<br>
## Ability
⦿ Parasitize<br>
　 Starts parasitizing the kill target at the time of use.<br>
　 The parasitism requires one meeting to complete,<br>
　 and during that meeting all players are notified that the Parasite has started parasitizing.<br>
　 When the parasitism completes, the target's role becomes [[Hijack Imposter]],<br>
　 and the Parasite's replacement role changes to a pure Crewmate.<br>
## Meeting Messages
| Message | Description |
|-----------|------|
| Parasite has started parasitizing someone... | Notifies that the Parasite activated<br>the "Parasitize" ability this turn |
### Settings
| Setting Name | (Setting/Default) | Description |
|-------|------|-|
| Parasite Kill Cooldown (s) | 0/180/1 (40) | The Parasite's kill cooldown |
| Parasitize Cooldown (s) | 0/180/1 (30) | Cooldown of the "Parasitize" ability |
| Grant NotVoter After Parasitism | On/Off (Off) | Whether to grant [Notvoter](https://github.com/KYMario/TownOfHost-K/ノットヴォウター/) to the Parasite after parasitizing |
| Cannot Fix Sabotage After Parasitism | On/Off (Off) | Whether the Parasite can fix sabotages after parasitizing |
| Task Completion Rate for Buff Application (%) | 0/100/5 (80) | The Parasite's task completion rate at which a Buff Add-on is granted to the [[Hijack Imposter]] |
| Hijack Imposter Kill Cooldown (s) | 0/180/1 (35) | The [[Hijack Imposter]]'s kill cooldown |
