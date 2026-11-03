# CustomPromation
A feature that lets you create and copy room promotion templates for use on Discord and elsewhere.
#### How to Define Templates
Basically, it can be configured just like the [template feature](https://github.com/tukasa0001/TownOfHost?tab=readme-ov-file#%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88).<br>
Edit `./TOHF-DATA/CustomPromation.txt`, which is located in the same folder as Among Us.<br>
Write entries in the form `tag:content`.<br>
Use \n or \<br> for line breaks.<br>
Also, writing it like {variable} automatically inserts that variable's content.<br>
| Variable Name | Content |
|---|---|
| RoomCode<br>Code | Room code |
| Map | Map name |
| Host<br>HostName | Host name |
| ModName | Mod name |
| AbbreviationModName<br>ForkId | Abbreviation of the mod name |
| ModColor | Mod color |
| ModVersion<br>PluginVersion<br>Version | Mod version |
| Roles | List of enabled roles |
| Server | Server name |
| BuildType | Build configuration |

Example:
```
p1:{Code}\n{Map}\n{Host}\n{ForkId}\n{Server}\nAnyone can join
p2:{Code}\n{ForkId}\n{Server}\n{Map}\nAnyone can join
p3:{Code}\nTOH-F\nAnyone can join
```
## How to Use Templates
In the in-game chat, type `/cmd gp [tag]` and send it.<br>
When the command is sent, the template corresponding to the specified tag is copied to your clipboard.
