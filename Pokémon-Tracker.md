***

# Overview
The Pokémon Tracker is a super customizable group of GUIs that display recent pokémon that match specific specs. Trackers are split into multiple configs, with the main config being `pixelmon-tracker.yml`, and each tracker being defined in their own file in the trackers folder. To maximize performance, all GUIs are static (everybody views the same GUI, meaning it's not repeated per-player - kinda like everybody opening the same chest) and updated off of the main thread. All GUIs update in real time, every second, showing off the exact moment a pokémon was updated. The main GUI can be seen by running `/recentspawns` with no arguments. Specific recentspawns GUIs may be opened using `/recentspawns <tracker>`. For permission nodes to use the command, see [here](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Commands-and-Permissions). Pokémon matching multiple specs will be displayed in all matching specs.

***

# Main Config
The main config includes most data on the main GUI and some other options, gone over below.
| Option | Description |
|-|-|
| `enabled` | Whether or not the tracker is enabled. Default `true`. Set to `false` to disable trackers from updating. This does not disable the `/recentspawns` command. |
| `prefix` | The prefix used when the player makes a syntax mistake in the `/recentspawns` command. |
| `save-interval` | How frequently, in seconds, that trackers save their contents. This is more to protect crashes from completely wiping the tracker. Trackers are automatically saved on shutdown. |
| `main-gui` | The static information for the main GUI, explained [here](#main-gui-config). |
| `status-replacers` | Explained [here](#status-replacers). |

## Main GUI Config
| Option | Description |
|-|-|
| `gui-title` | The title of the GUI. |
| `gui-size` | The size of the GUI. Must be a multiple of 9, no higher than 54. |
| `static-items` | The items that are always the same in the main GUI. These items will never update. To see how to declare an item, see [here](#item-config). |

### Item Config
This is how items should be defined. Each item should have it's own unique key. See below for the options available on items, and examples from the default main GUI. Both an `item` section and `slots` list are required to display the item.
| Option | Description |
|-|-|
| `material` | The material of the item. |
| `name` | The name of the item. |
| `lore` | The lore on the item. |
| `nbt` | The NBT on the item. Each key is the NBT to be set, and the value is what the NBT key is set to. |

**Examples (from the default config)**
```yaml
  static-items:
    gui-title:
      item:
        material: "PIXELMON_UI_ELEMENT"
        name: ""
        nbt:
          UIText: "&8&lSpawn Tracker"
          UITextScale: 30
          UITextJustification: 0
          UIXOffset: 10.5
          UIYOffset: -9
      slots:
        - 5
    gui-background:
      item:
        material: "PIXELMON_UI_ELEMENT"
        name: "&f"
        nbt:
          UIImageScaleX: 10.125
          UIImageScaleY: 3.5
          UIImage: "pixelmon:textures/gui/uielements/gui_outer.png"
          UIXOffset: -10
          UIYOffset: -3.5
      slots:
        - 1
    tracker-circles:
      item:
        material: "PIXELMON_UI_ELEMENT"
        name: "&f"
        nbt:
          UIImageScaleX: 2
          UIImageScaleY: 2
          UIImage: "pixelmon:textures/gui/uielements/tile_0348.png"
          UIXOffset: 9.125
          UIYOffset: -9
      slots:
        - 10
        - 13
        - 16
```

## Status Replacers
Status replacers are text in which replace on the pokémon item(s) based on the status of the pokémon. Status replacers are allowed anywhere text can be inputted on a pokémon item. There are 4 tracker statuses, which are the state the tracked pokémon is in. These 4 statuses are "alive", "caught", "defeated", and "despawned". Infinite status replacers are allowed. To use a status replacer, put the status replacer key inside curly braces where you would like the text, like so: "{status-replacer}".

***

# Tracker Configs
Tracker configs are what create individual trackers. Multiple trackers can be in the same file, and tracker files can be in infinite folders, as long as it's in the `/trackers/` folder. There are 4 trackers by default, "shiny", "legendary", "ultrabeast", and "hiddenability". "hiddenability" is not visible through the main GUI by default. You can create as many trackers as you want. The config is explained below.

## Config Setup
Each base key in each tracker config should be a spec. Available specs are the same as broadcasts, found [here](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Broadcasts#pok%C3%A9mon-specifications). Options available in each tracker are found below.
| Option | Description |
|-|-|
| `name` | The name of the tracker, used for save data and the `/recentspawns` command. |
| `amount-to-track` | The amount of pokémon to track and save. |
| `cover-items` | The items this tracker displays in the main GUI. These items parse [placeholders](#item-placeholders) as the latest tracked pokémon of the spec. If there is no last pokémon, NeoExtras creates a dummy MissingNo to fill in the place. With each cover item, 3 options are present: `clickable`, which determines whether or not clicking the item brings the player to the specific tracker GUI, `item`, which is the [item](#item-config) that is displayed in the main GUI, and `slots` which determine what slots in the main GUI to show the item. Removing this section means the tracker is not visible from the main GUI. |
| `recent-spawns-gui` | The config for the GUI this tracker is linked to. This GUI is shown when a player clicks on a `clickable` item, or runs the command `/recentspawns [trackerName]`. More information on the `recent-spawns-gui` config can be found below. |

## Recent Spawns GUI Config
| Option | Description |
|-|-|
| `gui-title` | The title of the GUI. |
| `gui-size` | The size of the GUI. Must be a multiple of 9, no higher than 54. |
| `baseline-items` | Baseline items are [item configs](#item-config) that can be used among different items. These exist so you don't have to fill a file with the same configuration over and over again. You can create infinite baseline items. |
| `items` | The [items](#item-config) displayed in this tracker GUI, explained better below. |

### Tracker Items
Tracker items are a little bit different than items in the main GUI. If an item has a `pokemon-link`, it will parse [placeholders](#placeholders). Options for tracker items are found below.
| Option | Description |
|-|-|
| `baseline-item` | The baseline item used for this item. |
| `item` | The [item config](#item-config) for this item if no `baseline-item` is found. |
| `pokemon-link` | The number pokémon in `amount-to-track` that this item will parse placeholders as. Multiple items can have the same `pokemon-link`. |
| `slots` | A list of slots in which this item will appear in the tracker GUI. |
| `is-back-button` | Whether or not clicking this item will take you back to the main GUI. |

### Item Placeholders
Items that support placeholders may use any placeholders from broadcasts [here](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Broadcasts#placeholders), and a couple extra time placeholders, found below.
| Placeholder | Description |
|-|-|
| `{time}` | Displays the last time the pokémon's status updated in `HH:MM:SS` format. |
| `{time-minutes}` | Displays the last time the pokémon's status updated in `MM:SS` format. |
| `{time-minutes-only}` | Displays the last time the pokémon's status updated in `MM` format.  |
| `{time-seconds}` | Displays the last time the pokémon's status updated in `SS` format.  |
| `{time-formatted}` | Displays the last time the pokémon's status updated with smart formatting, like "3 days, 4 hours, and 32 seconds". |

***
**This wiki is in progress, it may not have everything you're looking for.**