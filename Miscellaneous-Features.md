***

# Overview
Miscellaneous Features are the smaller features found in NeoExtras, each found below. All config related to these features is found in `miscellaneous.yml`.
Currently, Miscellaneous Features include:
- [External Damage Prevention](#external-damage-prevention)
- [Pokémon Collision Disabler](#pokémon-collision-disabler)
- [Citizens Message Cleaner](#citizens-message-cleaner)
- [AFK Spawn Disabler](#afk-spawn-disabler)
- [Sprite Head Blacklist](#sprite-head-blacklist)
- [Channeling Cooldown](#channeling-cooldown)
- [Pokéball Hit Commands](#pokéball-hit-commands)
- [Battle Toggler](#battle-toggler)
- [Dex OT Requirement](#dex-ot-requirement)

***

## External Damage Prevention
External Damage Prevention disables pokémon from being damaged by external sources like lava, fire, or drowning. Default on. To disable, set `prevent-external-damage` in `miscellaneous.yml` to `false`.

***

## Pokémon Collision Disabler
Pokémon Collision Disabler stops players and pokémon from being able to collide with other pokémon. Enabling this means players can no longer collide with each other, as well. Default off. To enable, set `disable-pokemon-collision` in `miscellaneous.yml` to `true`.

***

## Citizens Message Cleaner
Citizens Message Cleaner stops Citizens NPCs from displaying "[Citizens NPC] has no pokémon that can battle!" when a pokéball is thrown at it. Default on. To disable, set `disable-citizens-no-pokemon-messages` in `miscellaneous.yml` to `false`.

***

## AFK Spawn Disabler
AFK Spawn Disabler disables specific spawns on players when they are marked as AFK. Currently only supports EssentialsX and CMI by default. Support for more AFK solutions can be requested, or there is API to set your own. All options below are found under the `afk-spawn-disabler` section in `miscellaneous.yml`.
### Config
| Option | Default Value | Description |
|-|-|-|
| `all-spawns` | `false` | Disables all spawns below from occurring on AFK players. |
| `all-npcs` | `false` | Disables all NPC spawns from occurring on AFK players. |
| `trainers` | `true` | Disables all trainer spawns from occurring on AFK players. |
| `pokemon` | `false` | Disables all pokémon spawns from occurring on AFK players. |
| `shinies` | `true` | Disables shinies from spawning on AFK players. |
| `special-textures` | `true` | Disables special textured pokémon from spawning on AFK players. This is not yet implemented until [Texture Spawning](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Texture-Spawning) is. |
| `ultra-beasts` | `true` | Disables ultra beasts from spawning on AFK players. |
| `legendaries` | `true` | Disables legendaries from spawning on AFK players. |
| `wormholes` | `true` | Disables ultra space wormholes from spawning on AFK players. |

***

## Sprite Head Blacklist
Sprite Head Blacklist stops players from putting specific pokémon sprites on their head, or all. All options below are found under the `sprite-head-blacklist` section in `miscellaneous.yml`.
### Base Config
| Option | Default Value | Description |
|-|-|-|
| `enabled` | `true` | Whether or not the sprite head blacklist is enabled. |
| `blacklisted-sprites` | | Each sprite that is blacklisted from being on a player's head. See [here](#blacklisted-sprite-config) to see how to define a blacklisted sprite. |
| `blacklist-as-whitelist` | `false` | Whether or not the blacklist works as a whitelist, only allowing the `blacklisted-sprites`. |
| `disallow-sprite-message` | "{prefix} &4This sprite is blacklisted from putting on your head." | The message the player receives when a sprite is removed from their head. |

### Blacklisted Sprite Config
Each blacklisted sprite is defined by a key (must be different from other keys), and has 4 specification options, found below. Each specification option is optional, only one of the four is required to function.
| Option | Description |
|-|-|
| `species` | The species of the blacklisted sprite. Can be the pokémon name or dex number. |
| `form` | The form of the blacklisted sprite. Only including this will blacklist all sprites of this form. |
| `palette` | The palette of the blacklisted sprite. Only including this will blacklist all sprites of this palette. |
| `gender` | The gender of the blacklisted sprite. Only including this will blacklist all sprites of the specified gender. Accepts "male", "female", "none", or "genderless". |
| `extra-nbt` | Extra NBT that could be on the sprite. |

**Examples**
```yaml
  blacklisted-sprites:
    Example1:
      species: "Wailord"
    Example2:
      species: "Ninetales"
      form: "Alolan"
      palette: "Christmas"
      gender: "female"
    Example3:
      species: "797"
    Example4:
      extra-nbt:
        - "some-key:some-value" # To check for a specific value
        - "some-other-key" # To check for the key in general
```

***

## Channeling Cooldown
Channeling Cooldown stops players from using Channeling repeatedly, and puts a cooldown on it. This was made to hinder mass farming of Thunder Stone Ore.  All options below are found under the `channeling-cooldown` section in `miscellaneous.yml`.
### Base Config
| Option | Default Value | Description |
|-|-|-|
| `enabled` | `true` | Whether or not the channeling cooldown is enabled. |
| `cooldowns` | | The specific channeling cooldowns, defined using [these](#cooldown-section). |
| `disallowed-world-message` | "{prefix} &cYou cannot summon lightning in {world}!" | The message sent to the player when they attempt to use channeling in a disabled world. |

### Cooldown Section
These are the specific cooldowns for specific worlds, and the global cooldown. Firstly, NeoExtras searches for the world name. If the world name is not found as a cooldown, then NeoExtras uses global. Options found below. 
| Option | Description |
|-|-|
| `cooldown` | How many seconds channeling will be on cooldown for after use. Setting to 0 makes the world have no cooldown, and -1 disallows channeling from ever being in that world. |
| `cooldown-message` | The message sent when the player is on cooldown. Placeholders are "{seconds}" for how many seconds until they can use channeling again, and {world} for the world name. |

**Examples** 
```yaml
  cooldowns:
    "global":
      cooldown: 60
      cooldown-message: "{prefix} &cYou cannot summon lightning for another {seconds} seconds!"
    "example_world":
      cooldown: 120
      cooldown-message: "{prefix} &cYou cannot summon lightning in the Example World for another {seconds} seconds!"
    "ignored_world":
      cooldown: 0
    "disabled_world":
      cooldown: -1
    "disabled_world2":
      cooldown: -1
```

***

## Pokéball Hit Commands
Pokéball Hit Commands are commands linked to specific entities that execute when a player's party pokéball hits the entity. All options below are found under the `pokeball-hit-commands` section in `miscellaneous.yml`.
### Base Config
| Option | Default Value | Description |
|-|-|-|
| `enabled` | `false` | Whether or not Pokéball Hit Commands is enabled. |
| `uuids` | | The UUID section which determines the commands run by hitting the specified entity with a pokeball. |

### UUID Config
Each UUID key under `uuids` is a UUID Config. Each UUID should be owned by an entity. Options below are available in the UUID config.
| Option | Description |
|-|-|
| `cancel-event` | Whether or not the event gets cancelled when the specified entity is hit. |
| `commands` | A list of commands to be run when the specified entity is hit. |

**Example**
```yaml
  uuids:
    "8076ec7e-1272-275d-b4e1-0bc5045c763d":
      cancel-event: true
      commands:
        - battlesim ExampleTrainer {player}
```

***

## Battle Toggler
Battle Toggler is a command that toggles whether or not you are accepting battles from other players, to prevent the battle screen from opening up. To toggle your battle status, the command `/togglebattles` should be used. Only the lang is in this file. See [here](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Commands-And-Permissions) to see the permission to use the command.

***

## Dex OT Requirement
Dex OT Requirement is a feature that disables players from being able to dex pokémon that do not have their OT. To enable/disable, set `dex-requires-ot` to `true` or `false` respectively.
***