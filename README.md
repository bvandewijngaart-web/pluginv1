# PowerClasses (Paper 26.3, Java 25)

## Build
Install JDK 25 and Maven, then run `mvn package` in this folder.
The plugin is `target/PowerClasses-1.0.0.jar`. Put it in your server's `plugins` folder and restart.

No local setup: upload this folder to a GitHub repository (including `.github`),
open the Actions tab, and download the `PowerClasses` artifact from the finished run.

## Player commands
- `/ultimate` or Sneak + Swap Hands (Shift + F): activate ultimate
- `/classinfo`
- `/withdrawpower` (not in combat)
- `/withdrawclass`: exclusive class back to an item, rolls a normal class
- `/mauler breach|density`: while holding a mace

## OP commands
- `/classadmin exclusive <player> <atherial|void>`
- `/classadmin setclass <player> <class>`
- `/classadmin setpower <player> <0-4>`
- `/classadmin reroll <player>`

## Reroll recipe
Trial key in the middle, 4 diamond blocks above, below, left and right.

## The B key
A server plugin cannot see which keys a player presses. To use B, a player can install a
client-side keybind/macro mod and bind B to send `/ultimate`.

## Test checklist
1. Join: you get a random class and 2 power.
2. Die to another player: power drops by 1 and an orb drops.
3. Orb and `/withdrawpower`: power stays between 0 and 4.
4. Set each class with `setclass` and `setpower 4`, and try both abilities with a second player.
5. Mace hit, then hit again: blocked for 40s (5s for Mauler).
6. In combat: pearl and elytra blocked; logging out kills you.
7. Try to hold 2 totems: the extra one drops.

## Rule choices (times are in config.yml)
- Combat lasts 15s after a player hit. Kicks and server shutdowns are not punished;
  lost connections count as logging out.
- Assassin double damage requires invisibility. An exchange resets after 15s without hits.
- Void escape has a 1 minute cooldown; swap has 30s.
- Reaper damages every armour piece worn by 1-4 per charged hit.
- Exclusive class holders must withdraw before rerolling.
- At 0 power you drop no orb.
- Totems stored inside bundles or shulker boxes are not counted.
