***

# Overview
Broadcasts are exactly as they sound. They broadcast specific pokémon events. Possible events are [spawning](#spawning), [catching](#catching), [defeating](#defeating), [despawning](#despawning), and [hatching](#hatching). To disable all broadcasts, at the top of `pixelmon-broadcasts.yml`, change `enabled` to false.

## The Basics
Each message is determined by a [Pokémon Specification](#pokémon-specification). Messages are checked in the order they are put in the config, top to bottom. Once the pokémon matches one of the specs, no more will be checked. Each spec has 4 ways to send the message, found below.
| Option | Description |
|-|-|
| `global-message` | The message sent to all online players. |
| `player-message` | The message sent to the acting player. This is available in all events except for despawning. |
| `admin-message` | The message sent to online players with the permission `neoextras.broadcasts.adminmessage`. |
| `discord` | The discord message sent to the specified channel. The way to configure the discord message can be found [here](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Discord-Messages). There are discord specific placeholders, found [here](#discord-placeholders). |
***

**This wiki is in progress, it may not have everything you're looking for.**