***

# Overview
All commands and permissions added by NeoExtras are listed here. "[]" indicates that an argument is non-optional, while "<>" indicates that the argument is optional. "|" indicates that 

| Command | Permission | Description | Syntax | 
|-|-|-|-|
| `battlesim` | `neoextras.battlesim` | The command to start a [battlesim](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Battlesim) battle. | `/battlesim [virtualKey]` |
| `battlesim` | `neoextras.battlesim.[virtualKey]` | The permission used to allow players access to each virtual battle. | `/battlesim [virtualKey]` |
| `battlesim` | `neoextras.battlesim.other` | The permission used to be able to target another player to start a [battlesim](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Battlesim) battle. | `/battlesim [virtualKey] <target>` |
| `booster` | `neoextras.booster` | The command to start a booster for the target. The time argument uses [Time Input](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Time-Input), and the optional cause argument is used to pass who started the booster into messages. If the cause argument is not used, it will be replaced with the command sender's name. | `/booster start [boosterID] [target] [multiplier] [time] <cause>` |
| `booster` | `neoextras.booster` | The command to list boosts for a target. Clicking on a booster in this list will generate the stop command automatically by default. | `/booster list [type] [target]` |
| `booster` | `neoextras.booster` | The command to stop a booster. | `/booster stop [type] [target] [index]\|all` |
| `bossbomb` | `neoextras.bossbomb` | A command used to turn pokemon into bosses within a radius of the target. If a target is not declared, it will be assumed to be global. If radius is not declared, it will default to 100. If maxPokemon is not declared, it will default to no max. maxPokemon is counted per-player in the case of a global bossbomb. | `/bossbomb [bossType] <target> <radius> <maxPokemon>` |
| `cutlegendtimer` | `neoextras.cutlegendtimer` | A command used to cut time off of the current legend timer. The time argument uses [Time Input](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Time-Input). | `/cutlegendtimer [time]` |
| `neoextras` | `neoextras.reload` | The reload command for NeoExtras. The [module] argument can be `all`, `assets`, `battlesim`, `boosters`, `broadcasts`, `lang`, or `miscellaneous`. | `/neoextras reload [module]` |
| `pokepastegive` | `neoextras.pokepastegive` | A command used to give a player all pokémon from a pokepaste. | `/pokepastegive [player] [pokepaste]` |
| `recentspawns` | `neoextras.recentspawns` | The command to open the main [Pokémon Tracker](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Pokémon-Tracker) GUI. | `/recentspawns` |



**This wiki is in progress, it may not have everything you're looking for.**