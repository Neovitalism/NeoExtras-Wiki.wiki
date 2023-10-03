***
# Overview
Battlesim battles are config based virtual battles, with the possibility of trainer battles and wild battles. Each battle type functions differently. See more on the two types below. Battlesim folders support infinite subfolders, and each battlesim file supports infinite battlesim keys. 

***

# General Settings
These are settings that are provided to both virtual trainer battles and wild battles. Each key on the first level of a battlesim file is the key used in the battlesim command. All command lists accept "{player}" as a placeholder, replacing the player's name.

| Setting | Description | Possible Options | Default |
|-|-|-|-|
| `boss-tier` | The boss tier of the battle. | Any boss tier ID. | "none" |
| `evolution-item` | The evolution item(s) that the virtual battle owns. | "none", "mega", "dynamax", "both" | "none" |
| `battle-start-commands` | The commands run when the virtual battle begins. | A list of commands to run. | |
| `player-win-commands` | The commands run when the player wins the battle. | A list of commands to run. | |
| `player-loss-commands` | The commands run when the player loses the battle. | A list of commands to run. | |
| `can-battle-permission` | The permission required to battle this virtual battle. | Any permission node. | |
| `cannot-battle-message` | The message sent to the player if they do not have the `can-battle-permission`. | |
| `rules` | The rules that pertain to the battle. | [Rules Section](#Battle-Rules) | |

## Battle Rules

| Setting | Description | Possible Options | Default |
|-|-|-|-|
| `level-cap` | The highest level allowed in the battle. | Any number between 1 and 100. | 100 |
| `raise-to-cap` | Whether or not pokémon not at the level cap will be brought to it. | true, false | false |
| `full-heal` | Whether or not the player's party will be healed before the battle begins. | true, false | false |
| `max-pokemon-allowed` | The maximum of pokémon allowed in the player's party to be eligible to battle. | Any number between 1 and 6. | 6 |
| `battle-type` | The battle type of the virtual battle. | "single", "double", "horde", "raid", "rotation", "triple" | "single" |
| `special-evolution` | The evolution item(s) usable in the virtual battle. | "none", "mega", "dynamax", "both" | "none" |
| `clauses` | The battle clauses used in the battle. | [Clauses Section](#Battle-Clauses) | |

### Battle Clauses
All options here are provided by Pixelmon. Custom registered battle clauses are allowed in this section, however instead of using a custom key, they 



***

**This wiki is in progress, it may not have everything you're looking for.**