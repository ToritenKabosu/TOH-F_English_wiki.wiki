# Menu Crewmate Playground
![Crewmates in the background](https://github.com/user-attachments/assets/3810f8de-5b90-4a9e-b52d-8277a6bf1772)

## What Is This Feature?
A feature that lets you play with the crewmates in the main menu background by grabbing them with the mouse, moving them around, and spinning them.
You can also throw crewmates, change their size, pin them in place, and duplicate them.

## Controls
| Operation | Action |
| --- | --- |
| Click and drag a crewmate | You can freely carry the crewmate around |
| Scroll the mouse wheel while dragging a crewmate | Rotates the crewmate |
| Drag a crewmate + Shift + mouse wheel | Greatly increases the rotation speed, allowing ultra-fast spinning |
| Drag a crewmate + Ctrl + mouse wheel | Changes the crewmate's size |
| Release the mouse while dragging | Throws the crewmate using the momentum of the drag |
| Double-click the background | Calls the nearest crewmate to the mouse cursor |
| Right-click a crewmate | Pins the crewmate in place / unpins it |
| Right-drag a crewmate | Specifies the position to duplicate the crewmate |

## Special Behaviors
### Collisions Between Crewmates
- Throwing a crewmate into another one changes the trajectories of both crewmates involved in the collision.
- Collisions can also occur while crewmates are moving around naturally.
- Pinned crewmates do not move and are not affected by collisions with other crewmates.
### Powerful Blasts from Ultra-Fast Spinning
- Colliding a rapidly spinning crewmate with another one can send the other flying with great force.
- A powerful collision causes recoil that greatly reduces the spinning crewmate's rotation speed.
- Collisions during ultra-fast spinning may bounce off harder than usual.
### How Size Differences Affect Blast Strength
- When a small crewmate collides with a large one, the small crewmate is more likely to be blown away.
- Conversely, a large crewmate is less affected by colliding with a small one.
- The larger the size difference, the greater the difference in how the crewmates are blown away on impact.
### Pinned Crewmates
- Right-clicking pins the crewmate in place.
- Pinned crewmates do not move or spin, and cannot be thrown or called over by double-clicking.
- Right-clicking a pinned crewmate again unpins it.
- While pinned, the crewmate's color darkens slightly so you can tell it is pinned.
- Left-clicking a pinned crewmate unpins it and allows it to be dragged.
### Duplicating Crewmates
- Right-dragging a crewmate displays a ghost at the duplication position.
- While the ghost overlaps the original crewmate, it is displayed in red.
- The crewmate cannot be duplicated where the red ghost is displayed.
- Releasing the right click at a position that does not overlap the original spawns a new crewmate there.
- Duplicated crewmates can be handled just like the original.
- If you cancel the right-drag midway, or release the right click where duplication is not possible, no crewmate is duplicated.
### Natural Crewmate Movement
- Crewmates move around naturally within a certain range, their direction changing little by little.
- When crewmates get too close, they try to move away from each other.
- If a crewmate's movement speed drops, it gradually recovers to its minimum speed over time.
- Crewmates that move far off-screen may be collected from the menu background.
