***

# Overview
Broadcasts are exactly as they sound. They broadcast specific pokémon events. Possible events are found [here](#events). To disable all broadcasts, at the top of `pixelmon-broadcasts.yml`, change `enabled` to false. Each message is determined by a [Pokémon Specification](#pokémon-specifications). Messages are checked in the order they are put in the config, top to bottom. Once the pokémon matches one of the specs, no more will be checked, and the one that succeeded will broadcast. Each spec has 4 ways to send the message, found below. You can test any broadcast by running '/testbroadcast [broadcast-type]' and looking at a pokémon. All in-game messages support MiniMessage, as well as & codes.
| Option | Description |
|-|-|
| `global-message` | The message sent to all online players. |
| `player-message` | The message sent to the acting player. This is available in all events except for despawning. |
| `admin-message` | The message sent to online players with the permission `neoextras.broadcasts.adminmessage`. |
| `discord` | The discord message sent to the specified channel. The way to configure the discord message can be found [here](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Discord-Messages). There are discord specific placeholders, found [here](#discord-placeholders). |

## Events
These are the events in which broadcasts can occur. Possible events are spawning, catching, defeating, despawning, and hatching. Each event is it's own config section in `pixelmon-broadcasts.yml`.

## Pokémon Specifications
These are the specifications that broadcasts recognize, and will check for. Multiple specs must be separated by a comma.
| Option | Description | Example |
|-|-|-|
| `species:[speciesName]` | Checks for specific species of pokémon. Using multiple species specs act as "OR". |
| `form:[formName]` | Checks for the form of the pokémon. Using multiple form specs act as "OR". |
| `palette:[paletteName]` | Checks for the palette of the pokémon. Using multiple palette specs act as "OR". |
| `mythical` | Checks if the pokémon is mythical. Note: Mythical pokémon also fire the `legendary` spec. Using this spec with `ultrabeast` acts as "OR". |
| `legendary` | Checks if the pokémon is legendary. Using this spec with `ultrabeast` acts as "OR". |
| `ultrabeast` | Checks if the pokémon is an ultra beast. |
| `shiny` | Checks if the pokémon is shiny. (More specifically, if the pokémon's palette contains the word "shiny") |
| `hiddenability` | Checks if the pokémon is hidden ability. |
| `boss` | Whether or not the pokémon is a boss. |
| `boss:[bossTier]` | Whether or not the pokémon is the specified type of boss. |

## Placeholders
Placeholders are available for use in most events. If a placeholder only supports specific events, it will be specified in the description of the placeholder.
| Placeholder | Description |
|-|-|
| `{player}` | The name of the player responsible for the action. Does not work in despawning events. |
| `{self}` | The player the message was sent to. |
| `{pokemon}` | The name of the pokémon specified in the action. |
| `{pokemon-lowercase}` | The name of the pokémon in all lowercase characters. |
| `{pokemon-unlocalized}` | The name of the pokémon in all lowercase characters with no spaces and no dashes. |
| `{dex-number}` | The dex number of the pokémon. |
| `{form}` | The name of the pokémon's form. Puts a space afterwards if it finds a non-default value. |
| `{form-none}` | The name of the pokémon's form. Returns "None" if it finds the default value. |
| `{form-unlocalized}` | The name of the pokémon's form in all lowercase characters with no spaces and no dashes. |
| `{palette}` | The name of the pokémon's palette. Puts a space afterwards if it finds a non-default value. |
| `{palette-none}` | The name of the pokémon's palette. Returns "None" if it finds the default value. |
| `{type1}` | The pokémon's first type. |
| `{type1-colour}` | The hex colour assigned to the pokémon's first type. |
| `{type2}` | The pokémon's second type, if it has one. Returns "" if it does not have one. |
| `{type2-colour}` | The hex colour assigned to the pokémon's second type. Returns the first type's colour if it does not have one. |
| `{type2-none}` | The pokémon's second type, if it has one. Returns "None" if it does not have one. |
| `{level}` | The pokémon's level. |
| `{ability}` | The name of the pokémon's ability. |
| `{nature}` | The name of the pokémon's nature. |
| `{stat-hp}` | The pokémon's HP stat. |
| `{stat-atk}` | The pokémon's attack stat. |
| `{stat-def}` | The pokémon's defense stat. |
| `{stat-spatk}` | The pokémon's special attack stat. |
| `{stat-spdef}` | The pokémon's special defense stat. |
| `{stat-speed}` | The pokémon's speed stat. |
| `{ivs}` | The pokémon's IV percentage out of 100. (##.## format) |
| `{ivs-rounded}` | The pokémon's IV percentage out of 100. (## format) |
| `{iv-hp}` | The pokémon's HP IV. |
| `{iv-atk}` | The pokémon's attack IV. |
| `{iv-def}` | The pokémon's defense IV. |
| `{iv-spatk}` | The pokémon's special attack IV. |
| `{iv-spdef}` | The pokémon's special defense IV. |
| `{iv-speed}` | The pokémon's speed IV. |
| `{gender}` | The pokémon's gender. |
| `{growth}` | The pokémon's growth. |
| `{held-item}` | The pokémon's held item. If the pokémon is not holding an item, this returns "None". |
| `{boss}` | The name of the boss tier. I.E. For a legendary boss, this placeholder becomes "legendary". If the pokémon is not a boss, it returns "". |
| `{bossboss}` | The name of the boss tier, with " boss" attached. I.E. For a legendary boss, this placeholder becomes "legendary boss". If the pokémon is not a boss, it returns "". |
| `{boss-localized}` | The name of the boss tier, with the first letter of the boss ID capitalized. |
| `{bossboss-localized}` | The name of the boss tier, with the first letter of the boss ID capitalized, and " Boss" attached. |
| `{n}` | Changes to either an empty space or "n" based on whether a vowel is after a space. Intended usage: "a{n} {pokemon}" |
| `{s}` | Changes to "'s" or "'" based on the letter before being an s or not. Intended usage: "{player}{s} object" |
| `{x}` `{y}` `{z}` | The corresponding coordinate to the pokémon's location. Only works in spawning events. |
| `{biome}` | The name of the biome the pokémon is in. Only works in spawning events. |
| `{world}` | The name of the world the pokémon is in. Only works in spawning events. |
| `{entity-uuid}` | The pokémon entity's UUID. Only works in spawning events. |

### Discord Placeholders
These are placeholders specific to discord messages. These will not work in-game.
| Placeholder | Description |
|-|-|
| `{discordsrv-player-avatar}` | A link for the causing player's avatar, based on DiscordSRV's config. This doesn't work in the despawning section. |
| `{unix}` | The time of the event in unix format. |
| `{pokemon-sprite}` | Attempts to get the pokémon's sprite image, and includes it as the URL. This only works in author.image-url, thumbnail-url, and footer.image-url in the embed section due to a limitation with discord. Firstly, this placeholder checks against the loaded assets in /assets/. Reload the loaded assets with `/neoextras reload assets`. Custom palette and form sprites should be placed in the exact path they are in your resource pack to be loaded in. If a sprite is not found in the assets folder, this placeholder then goes on to check your Pixelmon jar for the sprite. If you're using the server jar, this will always fail. For this fallback, use the universal jar on your server. It makes no difference. If no sprite is found inside the Pixelmon jar, then this placeholder will return NeoExtra's icon as a fail-safe. This placeholder keeps the image's original size when adding it to the embed. To change the size, use `{pokemon-sprite:[size]}`, where [size] is the common size you want. |

***