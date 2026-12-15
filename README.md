# WildItemDrop

Collect the item held by a wild Pokémon when you knock it out. The item goes straight into the bag, with a message at the end of the battle.

Version: 1.0.0.0
Author: KIT
Dependencies: none

## Table of contents

- [What the plugin does](#what-the-plugin-does)
- [Installation](#installation)
- [Uninstallation](#uninstallation)
- [Configuration](#configuration)
- [Message text](#message-text)
- [Turning the system on and off](#turning-the-system-on-and-off)
- [Monkey-patching](#monkey-patching)
- [Public API reference](#public-api-reference)
- [Technical notes and limitations](#technical-notes-and-limitations)
- [Changelog](#changelog)

## What the plugin does

In vanilla PSDK, the item a wild Pokémon holds is only useful if you catch it. With Wild Loot, **knocking out** a wild Pokémon is enough: the item it holds is added to the player's bag.

The item comes from the data of Pokémon Studio (the common and rare held item percentages of the species). The plugin does not add any new drop table: it only collects what Studio already rolled for that Pokémon.

### Battle flow

1. The wild battle ends, and the engine plays its usual victory sequence (experience, money).
2. Right after it, the plugin goes through the wild Pokémon that were knocked out.
3. For each one that was holding an item:
   - the item is added to the bag (quantity 1);
   - it is removed from the Pokémon, so it can never be collected twice;
   - one message is shown (`You got the %{item} from the wild %{pokemon}!` in the default text).

### When nothing is dropped

| Situation | Result |
|---|---|
| Wild Pokémon knocked out, holding an item | Item goes to the bag |
| Wild Pokémon knocked out, holding nothing | Nothing happens |
| Wild Pokémon caught | It keeps its item, as in vanilla |
| Trainer battle | Not affected |
| Player loses or flees the battle | Not affected |

In a double battle against two wild Pokémon, each knocked-out Pokémon holding an item gives its own item and its own message.

## Installation

1. Put WildItemDrop.psdkplug in the scripts/ folder of your project.
2. Start the game once (from Pokémon Studio or Game.exe).

That's it. The system is active as soon as the game starts.

## Uninstallation

1. Delete scripts/WildItemDrop.psdkplug.
2. Delete the CSV 150000 if you want.

The plugin saves nothing in the save file, so existing saves keep working after uninstalling.

## Configuration

The settings are two constants at the top of the `WildItemDrop` module:

| Setting | Default | Meaning |
|---|---|---|
| `TEXT_FILE` | `150000` | Id of the custom text file that holds the message |
| `TEXT_INDEX` | `0` | Line of the message in that file |

Change these two values to match your project. They are only used to find the message, nothing else depends on them.

## Technical notes and limitations

- **Nothing is saved.** The plugin adds items to the bag and removes them from the Pokémon of the battle. That is all.
- **Wild battles only.** Trainer battles, fleeing and losing are never affected.
- **Caught Pokémon keep their item.** Only knocked-out Pokémon give theirs.
- **One item per Pokémon.** Pokémon hold at most one item, and the quantity added is always 1.
- **Item rates come from Studio.** To change how often an item drops, change the held item percentages of the species in Pokémon Studio.
- **Message timing.** The messages are shown after the engine's victory messages (experience, money). They use `display_message_and_wait`, so the player has to confirm each one.
- **Compatible** with any plugin that also uses `prepend` on the same class.

## Changelog

### 1.0.0.0

- Initial release.
