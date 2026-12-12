# Changelog

## 1.1.0

- **New: icon above quest objects.** Objects you still need for an unfinished quest objective now get the same kind of icon as herbs and ore.
  - New option "Icon above quest objects" (**on by default**).
  - Objects are recognised when their name matches an open objective in your quest log (e.g. "Bundle of Wood: 0/5").
  - Objects with a different name are learned the first time you loot a quest item from them. The chat tells you when that happens.
  - The icon disappears once the objective is finished or the quest is no longer in your quest log.
  - Quests under collapsed headers in the quest log are not checked, so keep the headers open.
- **New: settings per character.** The icon options, the icon size and the position of the minimap button are now saved for each character.
  - Each character starts with the settings you had before the update.
  - Learned herbs, ore and quest objects are still shared by all characters on the account, and so is the backup of your own game settings.
- **More objects known from the start**, so you no longer have to gather or loot them once first:
  - Herbs: Sungrass, Gromsblood, Dreamfoil, Mountain Silversage, Plaguebloom and Arthas' Tears in Felwood, and Demonsage and Marefoil in Mount Hyjal.
  - Quest objects: Pupellyverbos Port, Gahz'ridian Ornament, Blood of Heroes, Untainted Seed and Hyjal Owl Egg.
- `/shm live` now also shows whether the target is a quest object, and lists your open quest objectives.
- **Restart the game after updating.** A `/reload` is not enough for the settings per character to be saved.

## 1.0.0

- Initial release: the game's interact icon is shown above the nearest herb, ore vein or skinnable corpse, and on nothing else.
- Herbs and ore are recognised by their object ID, so the addon works in every client language. Unknown nodes are learned the first time you gather them.
- Options panel with minimap button and `/shm`: herbs, ore and skinnable corpses can be switched on and off, and the icon size can be set from 10% to 100%.
- The game settings the addon changes are saved and restored when all options are switched off.
- `/shm live` prints the current target and game settings for troubleshooting.
