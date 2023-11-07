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

***

## External Damage Prevention
External Damage Prevention disables pokémon from being damaged by external sources like lava, fire, or drowning. Default on. To disable, set `prevent-external-damage` in `miscellaneous.yml` to `false`.

## Pokémon Collision Disabler
Pokémon Collision Disabler stops players and pokémon from being able to collide with other pokémon. Enabling this means players can no longer collide with each other, as well. Default off. To enable, set `disable-pokemon-collision` in `miscellaneous.yml` to `true`.

## Citizens Message Cleaner
Citizens Message Cleaner stops Citizens NPCs from displaying "[Citizens NPC] has no pokémon that can battle!" when a pokéball is thrown at it. Default on. To disable, set `disable-citizens-no-pokemon-messages` in `miscellaneous.yml` to `false`.

## AFK Spawn Disabler
AFK Spawn Disabler disables specific spawns on players when they are marked as AFK. Currently only supports EssentialsX and CMI by default. Support for more AFK solutions can be requested, or there is API to set your own. All options are found under the `afk-spawn-disabler` section in `miscellaneous.yml`.
### Config
| Option | Default Value | Description |
|-|-|-|
| `all-spawns` | `false` | Disables all spawns below from occurring on AFK players. |
| `all-npcs` | `false` | Disables all NPC spawns from occurring on AFK players. |
| `trainers` | `true` | Disables all trainer spawns from occurring on AFK players. |
| `pokemon` | `false` | Disables all pokémon spawns from occurring on AFK players. |
| `shinies` | `true` | Disables shinies from spawning on AFK players. |
| `special-textures` | `true` | Disables special textured pokémon from spawning on AFK players. This is not yet implemented until [Texture Spawning](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Texture-Spawning) is. |
| `ultra-beasts` | `true` |
| `legendaries` | `true` |
| `wormholes` | `true` |

## Sprite Head Blacklist
Sprite Head Blacklist stops players from putting specific pokémon sprites on their head, or all.

## Channeling Cooldown
Channeling Cooldown stops players from using Channeling repeatedly, and puts a cooldown on it. This was made to hinder mass farming of Thunder Stone Ore.

## Pokéball Hit Commands
Pokéball Hit Commands are commands linked to specific entities that execute when a player's party pokéball hits the entity.

## Battle Toggler
Battle Toggler is a command that toggles whether or not you are accepting battles from other players, to prevent the battle screen from opening up. To toggle your battle status, the command `/togglebattles` should be used.

***

**This wiki is in progress, it may not have everything you're looking for.**