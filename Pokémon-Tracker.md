***

# Overview
The Pokémon Tracker is a super customizable group of GUIs that display recent pokémon that match specific specs. Trackers are split into multiple configs, with the main config being `pixelmon-tracker.yml`, and each tracker being defined in their own file in the trackers folder. To maximize performance, all GUIs are static (everybody views the same GUI, meaning it's not repeated per-player - kinda like everybody opening the same chest) and updated off of the main thread. All GUIs update in real time, every second, showing off the exact moment a pokémon was updated. The main GUI can be seen by running `/recentspawns` with no arguments. Specific recentspawns GUIs may be opened using `/recentspawns <tracker>`. For permission nodes to use the command, see [here](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Commands-and-Permissions).

***

## Main Config
The main config includes most data on the main GUI and some other options, gone over below.
| Option | Description |
|-|-|
| `enabled` | Whether or not the tracker is enabled. Default `true`. Set to `false` to disable trackers from updating. This does not disable the `/recentspawns` command. |
| `prefix` | The prefix used when the player makes a syntax mistake in the `/recentspawns` command. |
| `save-interval` | How frequently, in seconds, that trackers save their contents. This is more to protect crashes from completely wiping the tracker. Trackers are automatically saved on shutdown. |
| `main-gui` | The static information for the main GUI, explained [here](#main-gui-config). |
| `status-replacers` | Explained [here](#status-replacers). |

### Main GUI Config


### Status Replacers
Status replacers are text in which replace on the pokémon item(s) based on the status of the pokémon. Status replacers are allowed anywhere text can be inputted on a pokémon item. There are 4 tracker statuses, which are the state the tracked pokémon is in. These 4 statuses are "alive", "caught", "defeated", and "despawned". Infinite status replacers are allowed. To use a status replacer, put the status replacer key inside curly braces where you would like the text, like so: "{status-replacer}".

***

**This wiki is in progress, it may not have everything you're looking for.**