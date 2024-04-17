***
# Commands
"[ ]" indicates that an argument is non-optional, while "<>" indicates that the argument is optional.

| Command | Permission | Description | Syntax | 
|-|-|-|-|
| `battlesim` | `neoextras.battlesim` | The command to start a [Battlesim](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Battlesim) battle. | `/battlesim [virtualKey]` |
| `battlesim` | `neoextras.battlesim.[virtualKey]` | The permission used to allow players access to each [Battlesim](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Battlesim) battle. | `/battlesim [virtualKey]` |
| `battlesim` | `neoextras.battlesim.other` | The permission used to be able to target another player to start a [Battlesim](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Battlesim) battle. | `/battlesim [virtualKey] <target>` |
| `booster` | `neoextras.booster` | The command to start a booster for the target. The time argument uses [Time Input](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Time-Input), and the optional cause argument is used to pass who started the booster into messages. If the cause argument is not used, it will be replaced with the command sender's name. | `/booster start [boosterID] [target] [multiplier] [time] <cause>` |
| `booster` | `neoextras.booster` | The command to list boosts for a target. Clicking on a booster in this list will generate the stop command automatically by default. | `/booster list [type] [target]` |
| `booster` | `neoextras.booster` | The command to stop a booster. | `/booster stop [type] [target] [index]\|all` |
| `bossbomb` | `neoextras.bossbomb` | A command used to turn pokemon into bosses within a radius of the target. If a target is not declared, it will be assumed to be global. If radius is not declared, it will default to 100. If maxPokemon is not declared, it will default to no max. maxPokemon is counted per-player in the case of a global bossbomb. | `/bossbomb [bossType] <target> <radius> <maxPokemon>` |
| `cutlegendtimer` | `neoextras.cutlegendtimer` | A command used to cut time off of the current legend timer. The time argument uses [Time Input](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Time-Input). | `/cutlegendtimer [time]` |
| `getentityuuid` | `neoextras.getentityuuid` | A command to obtain the UUID of the entity you are looking at. When using this command, the UUID in chat is clickable to copy the UUID to your clipboard. | `/getentityuuid` |
| `neoextras` | `neoextras.reload` | The reload command for NeoExtras. The [module] argument can be `all`, `assets`, `battlesim`, `boosters`, `broadcasts`, `lang`, or `miscellaneous`. | `/neoextras reload [module]` |
| `nursenpc` | `neoextras.nursenpc` | A command to heal the player's party in the nearest (unoccupied) healer to the entity UUID or the player if the entity UUID is not included. To change the no open healer found text, add `<lang:gui\Snursejoy\Sfull>: "Your Text Here."` into `force-replacements.yml`. | `/nursenpc [player] <entityUUID>` |
| `pokepastegive` | `neoextras.pokepastegive` | A command used to give a player all pokémon from a pokepaste. | `/pokepastegive [player] [pokepaste]` |
| `recentspawns` | `neoextras.recentspawns` | The command to open the main [Pokémon Tracker](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Pokémon-Tracker) GUI. | `/recentspawns` |
| `recentspawns` | `neoextras.recentspawns.specific` | The command to open a specific [Pokémon Tracker](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Pokémon-Tracker) GUI. | `/recentspawns [trackerID]` |
| `removeband` | `neoextras.removeband` | A command to forcefully remove a mega or dynamax band from a player. | `/removeband [band] [player]` |
| `testbroadcast` | `neoextras.testbroadcast` | The command used to test a [Broadcast](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Broadcasts) by looking at the pokémon you'd like to test. The type argument can be `spawning`, `catching`, `defeating`, `despawning`, or `hatching`. | `/testbroadcast [type]` |
| `togglebattles` | `neoextras.togglebattles` | A command to allow players to toggle whether or not they can be battled. | `/togglebattles` |

***

# Extra Permissions
| Permission | Description |
|-|-|
| `neoextras.broadcasts.adminmessage` | The permission to allow a player to see the `admin-message` on a [Broadcast](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Broadcasts). |
| `neoextras.sprite.override` | The permission to allow a player to ignore the [Sprite Blacklist](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Miscellaneous-Features#Sprite-Blacklist). |
| `neoextras.dexotreq.bypass` | The permission to bypass the [OT requirement to dex](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Miscellaneous-Features#dex-ot-requirement) a pokemon. |

## Meta Permissions
| Permission | Description |
|-|-|
| `neoextras.booster.[booster]` | Applies a permanent booster to the player or group. Player meta permissions take priority over group meta permissions. | 

***