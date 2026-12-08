# Changelog

## Unreleased

- New option **Icon above quest objects**: the game's interact icon is shown above objects you still need for an open quest objective. Objects are recognised by name against your quest log, and learned by ID the first time they drop a quest item. The icon goes away once the objective is finished.
- `/shm live` now also shows whether the target counts as a quest object and lists the open objectives.
- Options (herbs, ore, corpses, quest objects, icon size, minimap button position) are now saved per character. Each character starts with the settings you had before. Learned nodes and the backup of your game settings stay shared by all characters on the account.

## 1.0.0

- Initial release: the game's interact icon is shown above the nearest herb, ore vein or skinnable corpse, and on nothing else.
- Herbs and ore are recognised by their object ID, so the addon works in every client language. Unknown nodes are learned the first time you gather them.
- Options panel with minimap button and `/shm`: herbs, ore and skinnable corpses can be switched on and off, and the icon size can be set from 10% to 100%.
- The game settings the addon changes are saved and restored when all options are switched off.
- `/shm live` prints the current target and game settings for troubleshooting.
