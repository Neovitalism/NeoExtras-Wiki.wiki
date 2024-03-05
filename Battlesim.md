***
# Overview
Battlesim battles are config based virtual battles, with the possibility of trainer battles and wild battles. Each battle type functions differently. See more on the two types below. Battlesim folders support infinite subfolders, and each battlesim file supports infinite battlesim keys. To declare a battlesim file to be a trainer, it must go in `/plugins/NeoExtras/battlesim/trainers/`. To declare a battlesim file to be wild, it must go in `/plugins/NeoExtras/battlesim/wild/`. To see how to start a battle, see [here](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Commands-and-Permissions).

***

# Settings
These are settings that are provided to both virtual trainer battles and wild battles. Each key on the first level of a battlesim file is the key used in the battlesim command. All command lists accept "{player}" as a placeholder, replacing the player's name, and support PlaceholderAPI placeholders parsed as the player. "Available in:" tells you what types of virtual battles the setting is available in.

| Setting | Description | Possible Options | Default | Available In: |
|-|-|-|-|-|
| `name` | The name of the trainer shown in the battle UI. | Any text. | | Trainer |
| `greeting` | The message the trainer gives in the battle UI upon entering battle. | Any text. | | Trainer |
| `trainer-win-message` | The message the trainer gives in the battle UI upon the trainer winning the battle. | Any text. | | Trainer |
| `trainer-lose-message` | The message the trainer gives in the battle UI upon the trainer losing the battle. | Any text. | | Trainer |
| `win-money` | The amount of money the trainer rewards to the player upon defeat. | Any integer. | 0 | Trainer |
| `fires-broadcasts` | Whether or not the virtual wild battles fire Broadcasts and get added to the Tracker. | true, false | false | Wild |
| `boss-tier` | The boss tier of the battle. | Any boss tier ID. | "none" | Both |
| `battle-ai` | The battle AI of the trainer. | "advanced", "aggressive", "default", "random", "tactical" | "default" | Trainer |
| `evolution-item` | The evolution item(s) that the virtual battle owns. | "none", "mega", "dynamax", "both" | "none" | Both |
| `battle-start-commands` | The commands run when the virtual battle begins. | A list of commands to run. | | Both |
| `player-catch-commands` | The commands run when the player catches the virtual wild pokémon. | A list of commands to run. | | Wild |
| `player-win-commands` | The commands run when the player wins the battle. | A list of commands to run. | | Both |
| `player-forfeit-commands` | The commands run when the player forfeits against the virtual trainer. | A list of commands to run. | | Trainer |
| `player-flee-commands` | The commands run when the player flees from the virtual wild battle. | A list of commands to run. | | Wild |
| `player-loss-commands` | The commands run when the player loses the battle. | A list of commands to run. | | Both |
| `can-battle-permission` | The permission required to battle this virtual battle. | Any permission node. | | Both |
| `cannot-battle-message` | The message sent to the player if they do not have the `can-battle-permission`. | Any text. | | Both |
| `rules` | The rules that pertain to the battle. | [Rules Section](#Battle-Rules) | | Both |
| `team` | The virtual battle's team. | [Team Section](#Team-Section) | | Both |

## Battle Rules
All rules are available in both Trainer and Wild virtual battles.

| Setting | Description | Possible Options | Default |
|-|-|-|-|
| `level-cap` | The highest level allowed in the battle. | Any number between 1 and 100. | 100 |
| `raise-to-cap` | Whether or not pokémon not at the level cap will be brought to it. | true, false | false |
| `full-heal` | Whether or not the player's party will be healed before the battle begins. | true, false | false |
| `min-pokemon-allowed` | The minimum of pokémon allowed in the player's party to be eligible to battle. If the battle-type requires more pokemon than this value, this value will be altered to match the battle-type requirement. | Any number between 1 and 6. | 1 |
| `max-pokemon-allowed` | The maximum of pokémon allowed in the player's party to be eligible to battle. | Any number between 1 and 6. | 6 |
| `battle-type` | The battle type of the virtual battle. | "single", "double", "horde", "raid", "rotation", "triple" | "single" |
| `special-evolution` | The evolution item(s) usable in the virtual battle. | "none", "mega", "dynamax", "both" | "none" |
| `clauses` | The battle clauses used in the battle. | [Clauses Section](#Battle-Clauses) | |

### Battle Clauses
All options here are provided by Pixelmon. Custom registered battle clauses are allowed in this section, however instead of using a custom key, they directly use the clause's ID in both the clause section and rejection messages. All clauses are available in both Trainer and Wild virtual battles.

| Setting | Description | Possible Options | Default |
|-|-|-|-|
| `bag-clause` | Trainers cannot use items from their bags during battle. | true, false | false |
| `baton-pass-clause` | Pokémon with the move Beton Pass cannot be used. | true, false | false |
| `baton-pass-1-clause` | Only one Pokémon on a team can have the move beton pass. | true, false | false |
| `chatter-clause` | Pokémon with the move chatter cannot be used. | true, false | false |
| `drizzle-clause` | Pokémon with the ability Drizzle cannot be used. | true, false | false |
| `drizzle-swim-clause` | A team cannot have a Pokémon with the ability Drizzle and another Pokémon with the ability Swift Swim. | true, false | false |
| `drought-clause` | Pokémon with the ability Drought cannot be used. | true, false | false |
| `endless-battle-clause` | Pokémon cannot have a combination of held items, moves, and abilities that would allow a battle to proceed endlessly. | true, false | false |
| `evasion-clause` | Pokémon with the moves Double Team or Minimize cannot be used. | true, false | false |
| `evasion-ability-clause` | Pokémon with abilities that raise evasiveness cannot be used. | true, false | false |
| `cannot-forfeit` | The player cannot forfeit the battle. | true, false | false |
| `inverse-battle` | Type matchups are reversed. | true, false | false |
| `item-clause` | A team cannot have multiple Pokémon with the same held item. | true, false | false |
| `legendary-clause` | Legendary Pokémon cannot be used. | true, false | false |
| `mega-clause` | Mega Evolution cannot be used. | true, false | false |
| `moody-clause` | Pokémon with the ability Moody cannot be used. | true, false | false |
| `ohko-clause` | Pokémon with the moves Fissure, Guillotine, Horn Drill or Sheer Cold cannot be used. | true, false | false |
| `species-clause` | A team cannot have multiple Pokémon that have the same Pokédex number. | true, false | false |
| `sand-stream-clause` | Pokémon with the ability Sand Stream cannot be used. | true, false | false |
| `shadow-tag-clause` | Pokémon with the ability Shadow Tag cannot be used. | true, false | false |
| `sky-battle` | Only airborne Pokémon can be used. Certain ground-reliant moves cannot be used. | true, false | false |
| `sleep-clause` | Only one Pokémon on a team can be asleep at a time. | true, false | false |
| `smash-pass-clause` | Pokémon that have both the moves Shell Smash and Baton Pass cannot be used. | true, false | false |
| `snow-warning-clause` | Pokémon with the ability Snow Warning cannot be used. | true, false | false |
| `soul-dew-clause` | Latias and Latios that are holding a Soul Dew cannot be used. | true, false | false |
| `speed-pass-clause` | Pokémon that have the move Baton Pass, a move/ability that boosts speed, and a move/ability that boosts another stat cannot be used. | true, false | false |
| `swagger-clause` | Pokémon with the move Swagger cannot be used. | true, false | false |
| `weather-speed-clause` | A team cannot have a Pokémon with a weather-setting ability and a Pokémon with an ability that boosts speed when that weather is active. | true, false | false |

## Team Section
This section determines the team that the virtual battle has. If the team section contains more pokémon than the battle allows, pokémon will be chosen at complete random to put into the team every time the virtual battle is battled. You can have an infinite amount of pokémon in a team section.

| Setting | Description | Possible Options | Default | Available In: |
|-|-|-|-|-|
| `amount-of-pokemon` | The amount of pokémon the virtual trainer will have in their party. How many pokémon will be in a virtual wild battle is determined by the amount of pokémon that the `battle-type` battle rule allows. | 1-6 | 6 | Trainer |
| `pokepaste` | Using pokepaste adds all pokémon from the pokepaste to the team list. Pokémon added from the paste will not change any stats dynamically. | A pokepaste link. | | Both |
| Infinite Pokémon Keys | Each key represents a single pokémon. The key itself must be different for every pokémon in the specific team section, and is not used anywhere except for as a separator here. | [Pokémon Config](#pokémon-config) | | Both |

### Pokémon Config
Pokémon configs are loaded in a very specific way. Firstly, the `spec` inputted is loaded, then overrides are applied. Every pokémon done through Pokémon Keys are dynamic, meaning every time you battle the virtual battle, the pokémon can be different.

| Setting | Description | Possible Options | Default |
|-|-|-|-|
| `spec` | The initial spec to be loaded. Species, form, and palette all belong here. This uses the same specs as the /pokegive command. You could technically create your entire pokémon through this. | Any pokémon spec. | "random" |
| `overrides` | Overrides change specific details on the virtual pokémon. | [Pokémon Override Section](#Pokémon-Override-Section) | |

### Pokémon Override Section

| Setting | Description | Possible Options | Default |
|-|-|-|-|
| `ability` | The pokémon's ability. | Any ability ID. | A random ability from the pokémon. |
| `evs` | The pokémon's evs. This section comes with 6 child keys, `hp`, `atk`, `def`, `spatk`, `spdef`, and `speed`, which correspond to their respective stats. | Any child key or combination of child keys, each connected to an integer. | All children set to 0. |
| `gender` | The pokémon's gender. | "male", "female", "genderless" | A random gender, based on the pokémon's gender ratio. |
| `growth` | The pokémon's growth. | "Microscopic", "Pygmy", "Runt", "Small", "Ordinary", "Huge", "Giant", "Enormous", "Ginormous" | A random growth between Pygmy and Enormous. |
| `held-item` | The pokémon's held item. | The material name of any item, formatted as "namespace":"itemName". | No held item. |
| `ivs` | The pokémon's ivs. This section comes with 7 child keys, 6 of which correspond to their respective stats: `hp`, `atk`, `def`, `spatk`, `spdef`, and `speed`, the final child key being `guaranteed-max` which sets that amount of random stats to 31. | Any child key or combination of child keys, each connected to an integer. | Random IVs, 0 `guaranteed-max`. |
| `level` | The pokémon's level. | Any number between 1 and 100. | A random level within the pokémon's spawnset. |
| `moves` | A list of the pokémon's moves. | A list with any move names. | Random moves within the pokémon's levelup learnset. |
| `nature` | The pokémon's nature. | The ID of any nature. | A random nature. |
| `nickname` | The pokémon's nickname. | Any text. Supports colour codes. | No nickname. |
| `unbreedable` | Whether or not the pokémon is unbreedable. | true, false | false |
| `uncatchable` | Whether or not the pokémon is uncatchable. | true, false | false |
| `untradable` | Whether or not the pokémon is untradable. | true, false | false |

***

# Rejection Messages
Rejection messages are all found in the `/NeoExtras/lang/battlesim-lang.yml` file. Each rejection message corresponds to a different reason why the player cannot battle the virtual battle. Each rejection message has a "player" and "sender" message. Player messages are sent to the player targetted in the command, and sender messages are sent to the sender of the command. If the player and sender are the same player, only the player message will be sent. Custom rejection reasons and messages can be added via the [API](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Developer-API).

| Rejection Key | Cause |
|-|-|
| `already-in-battle` | The player is already in a battle. |
| `no-pokemon` | The player has no pokémon in their party. |
| `not-enough-pokemon` | The player has less pokémon in their party than the `battle-type` requires. |
| `too-many-pokemon-fainted` | The player has less alive pokémon in their party than the `battle-type` requires. |
| `too-many-pokemon` | The player has more pokémon in their party than `max-pokemon-allowed`. |
| `over-level-cap` | At least 1 pokémon in the player's party is over the `level-cap`. This is ignored if `raise-to-cap` is true. |
| `baton-pass-clause` | The player's party does not satisfy the `baton-pass-clause` clause. |
| `baton-pass-1-clause` | The player's party does not satisfy the `baton-pass-1-clause` clause. |
| `chatter-clause` | The player's party does not satisfy the `chatter-clause` clause. |
| `drizzle-clause` | The player's party does not satisfy the `drizzle-clause` clause. |
| `drizzle-swim-clause` | The player's party does not satisfy the `drizzle-swim-clause` clause. |
| `drought-clause` | The player's party does not satisfy the `drought-clause` clause. |
| `endless-battle-clause` | The player's party does not satisfy the `endless-battle-clause` clause. |
| `evasion-clause` | The player's party does not satisfy the `evasion-clause` clause. |
| `evasion-ability-clause` | The player's party does not satisfy the `evasion-ability-clause` clause. |
| `item-clause` | The player's party does not satisfy the `item-clause` clause. |
| `legendary-clause` | The player's party does not satisfy the `legendary-clause` clause. |
| `mega-clause` | The player's party does not satisfy the `mega-clause` clause. |
| `moody-clause` | The player's party does not satisfy the `moody-clause` clause. |
| `ohko-clause` | The player's party does not satisfy the `ohko-clause` clause. |
| `species-clause` | The player's party does not satisfy the `species-clause` clause. |
| `sand-stream-clause` | The player's party does not satisfy the `sand-stream-clause` clause. |
| `shadow-tag-clause` | The player's party does not satisfy the `shadow-tag-clause` clause. |
| `sky-battle` | The player's party does not satisfy the `sky-battle` clause. |
| `smash-pass-clause` | The player's party does not satisfy the `smash-pass-clause` clause. |
| `snow-warning-clause` | The player's party does not satisfy the `snow-warning-clause` clause. |
| `soul-dew-clause` | The player's party does not satisfy the `soul-dew-clause` clause. |
| `speed-pass-clause` | The player's party does not satisfy the `speed-pass-clause` clause. |
| `swagger-clause` | The player's party does not satisfy the `swagger-clause` clause. |
| `weather-speed-clause` | The player's party does not satisfy the `weather-speed-clause` clause. |

***