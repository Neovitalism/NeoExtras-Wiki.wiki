***

# Overview
Boosters do exactly as their name implies; they boost rates, chances, or values. Boosters typically follow the default config settings, which are all explained below. There are currently 7 built-in boosters by default: [catch](#catch-booster), [eggsteps](#egg-steps-booster), [experience](#experience-booster), [hiddenability](#hidden-ability-booster), [iv](#iv-booster), [legendary](#legendary-booster), and [shiny](#shiny-booster). Each booster is further explained in it's corresponding section, found by clicking on the name in the previous sentence. Active boosters are saved to reboot across reboots to `/plugins/NeoExtras/data/active-boosts.yml`. To see how to start, stop, and list boosts, click [here](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Commands-and-Permissions). More boosters can be added through the API, found [here](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Developer-API#Boosters).

Fun Fact: There is no default config for boosters, or their lang file. All configs to do with boosters are done programmatically.

***

# General Settings

The settings found present in nearly every booster. Some boosters may have extra settings. See the respective booster category for settings not found here. The settings config for each booster is `boosters.yml`.

| Setting | Description | Possible Values | Default |
|-|-|-|-|
| `enabled` | Whether or not the booster is enabled, and calculations are handled by NeoExtras. | true, false | true |
| `stack-type` | How boosters of the same type work with each other. | [StackType](#Stack-Types) | "NONE" |
| `global-personal-stack-type` | How global and personal boosters stack with each other. | [ExtraStackType](#Extra-Stack-Types) | "MULTIPLY" |
| `permanent-temporary-stack-type` | How permanent and temporary boosters stack together. | [ExtraStackType](#Extra-Stack-Types) | "MULTIPLY" |
| `permanent-world-boosters` | Permanent world boosts by world name. | A list of worlds, formatted as [WorldName]:[Double] | When the config is generated, this section populates with all worlds set to a 1.0 boost. |
| `max-world-boost` | The highest boost a world boost can achieve. | [Double] | 1000.0 |
| `max-global-boost` | The highest boost a global boost can achieve. | [Double] | 1000.0 |

Permanent player boosts are given via the meta permission `neoextras.booster.[Booster]`.  
Player boosts are not capped by config, but instead capped via the meta permission `neoextras.booster.[Booster].maxboost`.

***

# Stack Types
| StackType | Description |
|-|-|
| "TIME" | Adds the time of similar multipliers (doesn't allow different booster values). |
| "ADD-BOOSTER" | Causes all active boosters to add together, while running on their separate timers. |
| "MULTIPLY-BOOSTER" | Causes all active boosters to multiply together, while running on their separate timers. |
| "QUEUE" | Sets any boosters to be activated once the current booster expires. |
| "TIME-QUEUE" | Adds the time together of similar multipliers and queues the next booster to be activated once the current booster expires. |
| "PRIORITIZED" | Forces only the highest/strongest booster to take effect immediately, while the rest of the timers run in the background. |
| "PRIORITIZED-TIME" | Forces only the highest/strongest booster to take effect immediately. The rest of the timers run in the background, while also stacking the time of common boosters. |
| "PRIORITIZED-QUEUE" | Pauses the timer on lower boosters for the higher boosters, and then restarts the timer when the higher booster ends. |
| "NONE" | Does not stack any boosters in any way, and instead does not allow boosters to be used while another is running. |

### Extra Stack Types
| ExtraStackType | Desctription |
|-|-|
| "ADD" | Adds the values together. |
| "MULTIPLY" | Multiplies the values together. |

***

# General Placeholders

The placeholders added by nearly every booster if PlaceholderAPI is installed. These placeholders can also be found in tab-complete when typing `/papi parse me %neoextras_booster_` in-game. Boosters may add extra placeholders, found in their respective booster category. [booster] is the ID of the booster.

### Player Placeholders
All player boosters require the player to be online to parse.

| Placeholder | Description |
|-|-|
| `%neoextras_booster_[booster]_player_temp%` | The player's active temporary boost. |
| `%neoextras_booster_[booster]_player_temp_percent%` | The player's active temporary boost, as a percent. |
| `%neoextras_booster_[booster]_player_perm%` | The player's permanent boost. |
| `%neoextras_booster_[booster]_player_perm_percent%` | The player's permanent boost, as a percent. |
| `%neoextras_booster_[booster]_player_total%` | The player's temporary and permanent boost together. |
| `%neoextras_booster_[booster]_player_total_percent%` | The player's temporary and permanent boost together, as a percent. |
| `%neoextras_booster_[booster]_player_multiplier%` | The player's total calculated boost from global, worldly, and player boosts. |
| `%neoextras_booster_[booster]_player_multiplier_percent%` | The player's total calculated boost from global, worldly, and player boosts, as a percent. |
| `%neoextras_booster_[booster]_player_has_temp%` | Whether or not the player's current temporary boost is equal to 1 in true/false notation. |
| `%neoextras_booster_[booster]_player_has_perm%` | Whether or not the player's current permanent boost is equal to 1 in true/false notation. |
| `%neoextras_booster_[booster]_player_max_temp%` | The maximum boost the player can have, determined by their meta permission. |
| `%neoextras_booster_[booster]_player_time_left%` | The time left on the player's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as HH:MM:SS. If no boost is active, this returns "\*\*:\*\*:\*\*". |
| `%neoextras_booster_[booster]_player_time_left_minutes%` | The time left on the player's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as MM:SS. If no boost is active, this returns "\*\*:\*\*". |
| `%neoextras_booster_[booster]_player_time_left_minutes_only%` | The time left on the player's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as MM. If no boost is active, this returns "\*\*". |
| `%neoextras_booster_[booster]_player_time_left_seconds%` | The time left on the player's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as SS. If no boost is active, this returns "\*\*". |
| `%neoextras_booster_[booster]_player_time_left_formatted%` | The time left on the player's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, with smart formatting. If no boost is active, this returns "0 seconds". |

**Queue Placeholders**  
All placeholders below are for queue stack types only, and will return "No Queue." if the booster specified is not configured to be a queue stack type.

| Placeholder | Description |
|-|-|
| `%neoextras_booster_[booster]_player_queue_count%` | The amount of boosts queued for player. |
| `%neoextras_booster_[booster]_player_queue_next%` | The value of the player's next queued booster. Returns "*" if there are no boosts queued. |
| `%neoextras_booster_[booster]_player_queue_next_percent%` | The value of the player's next queued booster, as a percent. Returns "*" if there are no boosts queued. |
| `%neoextras_booster_[booster]_player_queue_next_time%` | The time left on the player's next queued booster, as HH:MM:SS. If no boost is active, this returns "\*\*:\*\*:\*\*". |
| `%neoextras_booster_[booster]_player_queue_next_time_minutes%` | The time left on the player's next queued booster, as MM:SS. If no boost is active, this returns "\*\*:\*\*". |
| `%neoextras_booster_[booster]_player_queue_next_time_minutes_only%` | The time left on the player's next queued booster, as MM. If no boost is active, this returns "\*\*". |
| `%neoextras_booster_[booster]_player_queue_next_time_seconds%` | The time left on the player's next queued booster, as SS. If no boost is active, this returns "\*\*". |
| `%neoextras_booster_[booster]_player_queue_next_time_formatted%` | The time left on the player's next queued booster, with smart formatting. If no boost is active, this returns "0 seconds". |
| `%neoextras_booster_[booster]_player_queue_time%` | The total time of all of the player's queued boosts, as HH:MM:SS. If no boost is active, this returns "\*\*:\*\*:\*\*". |
| `%neoextras_booster_[booster]_player_queue_time_minutes%` | The total time of all of the player's queued boosts, as MM:SS. If no boost is active, this returns "\*\*:\*\*". |
| `%neoextras_booster_[booster]_player_queue_time_minutes_only%` | The total time of all of the player's queued boosts, as MM. If no boost is active, this returns "\*\*". |
| `%neoextras_booster_[booster]_player_queue_time_seconds%` | The total time of all of the player's queued boosts, as SS. If no boost is active, this returns "\*\*". |
| `%neoextras_booster_[booster]_player_queue_time_formatted%` | The total time of all of the player's queued boosts, with smart formatting. If no boost is active, this returns "0 seconds". |

### World Placeholders
World placeholders are also typically added by every booster, and are generated for every world. [world] is the name of the world you'd like to parse as.
| Placeholder | Description | Requires Player |
|-|-|-|
| `%neoextras_booster_[booster]_world_temp%` | The world that the player is in's active temporary boost. | yes |
| `%neoextras_booster_[booster]_world_temp_percent%` | The world that the player is in's active temporary boost, as a percent. | yes |
| `%neoextras_booster_[booster]_world_perm%` | The world that the player is in's permanent boost. | yes |
| `%neoextras_booster_[booster]_world_perm_percent%` | The world that the player is in's permanent boost, as a percent. | yes |
| `%neoextras_booster_[booster]_world_total%` | The world that the player is in's temporary and permanent boost together. | yes |
| `%neoextras_booster_[booster]_world_total_percent%` | The world that the player is in's temporary and permanent boost together, as a percent. | yes |
| `%neoextras_booster_[booster]_world_has_temp%` | Whether or not the world that the player is in's current temporary boost is equal to 1 in true/false notation. | yes |
| `%neoextras_booster_[booster]_world_has_perm%` | Whether or not the world that the player is in's current permanent boost is equal to 1 in true/false notation. | yes |
| `%neoextras_booster_[booster]_world_max_temp%` | The value of maximum-world-boost from the config. | no |
| `%neoextras_booster_[booster]_world_time_left%` | The time left on the world that the player is in's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as HH:MM:SS. If no boost is active, this returns "\*\*:\*\*:\*\*". | yes |
| `%neoextras_booster_[booster]_world_time_left_minutes%` | The time left on the world that the player is in's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as MM:SS. If no boost is active, this returns "\*\*:\*\*". | yes |
| `%neoextras_booster_[booster]_world_time_left_minutes_only%` | The time left on the world that the player is in's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as MM. If no boost is active, this returns "\*\*". | yes |
| `%neoextras_booster_[booster]_world_time_left_seconds%` | The time left on the world that the player is in's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as SS. If no boost is active, this returns "\*\*". | yes |
| `%neoextras_booster_[booster]_world_time_left_formatted%` | The time left on the world that the player is in's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, with smart formatting. If no boost is active, this returns "0 seconds". | yes |
| `%neoextras_booster_[booster]_world_[world]_temp%` | The target world's active temporary boost. | no |
| `%neoextras_booster_[booster]_world_[world]_temp_percent%` | The target world's active temporary boost, as a percent. | no |
| `%neoextras_booster_[booster]_world_[world]_perm%` | The target world's permanent boost. | no |
| `%neoextras_booster_[booster]_world_[world]_perm_percent%` | The target world's permanent boost, as a percent. | no |
| `%neoextras_booster_[booster]_world_[world]_total%` | The target world's temporary and permanent boost together. | no |
| `%neoextras_booster_[booster]_world_[world]_total_percent%` | The target world's temporary and permanent boost together, as a percent. | no |
| `%neoextras_booster_[booster]_world_[world]_has_temp%` | Whether or not the target world's current temporary boost is equal to 1 in true/false notation. | no |
| `%neoextras_booster_[booster]_world_[world]_has_perm%` | Whether or not the target world's current permanent boost is equal to 1 in true/false notation. | no |
| `%neoextras_booster_[booster]_world_[world]_max_temp%` | The value of maximum-world-boost from the config. | no |
| `%neoextras_booster_[booster]_world_[world]_time_left%` | The time left on the target world's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as HH:MM:SS. If no boost is active, this returns "\*\*:\*\*:\*\*". | no |
| `%neoextras_booster_[booster]_world_[world]_time_left_minutes%` | The time left on the target world's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as MM:SS. If no boost is active, this returns "\*\*:\*\*". | no |
| `%neoextras_booster_[booster]_world_[world]_time_left_minutes_only%` | The time left on the target world's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as MM. If no boost is active, this returns "\*\*". | no |
| `%neoextras_booster_[booster]_world_[world]_time_left_seconds%` | The time left on the target world's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as SS. If no boost is active, this returns "\*\*". | no |
| `%neoextras_booster_[booster]_world_[world]_time_left_formatted%` | The time left on the target world's most recent temporary booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, with smart formatting. If no boost is active, this returns "0 seconds". | no |

**Queue Placeholders**  
All placeholders below are for queue stack types only, and will return "No Queue." if the booster specified is not configured to be a queue stack type.

| Placeholder | Description | Requires Player |
|-|-|-|
| `%neoextras_booster_[booster]_world_queue_count%` | The amount of boosts queued for the world that the player is in. | yes |
| `%neoextras_booster_[booster]_world_queue_next%` | The value of the world that the player is in's next queued booster. Returns "*" if there are no boosts queued. | yes |
| `%neoextras_booster_[booster]_world_queue_next_percent%` | The value of the world that the player is in's next queued booster, as a percent. Returns "*" if there are no boosts queued. | yes |
| `%neoextras_booster_[booster]_world_queue_next_time%` | The time left on the world that the player is in's next queued booster, as HH:MM:SS. If no boost is active, this returns "\*\*:\*\*:\*\*". | yes |
| `%neoextras_booster_[booster]_world_queue_next_time_minutes%` | The time left on the world that the player is in's next queued booster, as MM:SS. If no boost is active, this returns "\*\*:\*\*". | yes |
| `%neoextras_booster_[booster]_world_queue_next_time_minutes_only%` | The time left on the world that the player is in's next queued booster, as MM. If no boost is active, this returns "\*\*". | yes |
| `%neoextras_booster_[booster]_world_queue_next_time_seconds%` | The time left on the world that the player is in's next queued booster, as SS. If no boost is active, this returns "\*\*". | yes |
| `%neoextras_booster_[booster]_world_queue_next_time_formatted%` | The time left on the world that the player is in's next queued booster, with smart formatting. If no boost is active, this returns "0 seconds". | yes |
| `%neoextras_booster_[booster]_world_queue_time%` | The total time of all of the world that the player is in's queued boosts, as HH:MM:SS. If no boost is active, this returns "\*\*:\*\*:\*\*". | yes |
| `%neoextras_booster_[booster]_world_queue_time_minutes%` | The total time of all of the world that the player is in's queued boosts, as MM:SS. If no boost is active, this returns "\*\*:\*\*". | yes |
| `%neoextras_booster_[booster]_world_queue_time_minutes_only%` | The total time of all of the world that the player is in's queued boosts, as MM. If no boost is active, this returns "\*\*". | yes |
| `%neoextras_booster_[booster]_world_queue_time_seconds%` | The total time of all of the world that the player is in's queued boosts, as SS. If no boost is active, this returns "\*\*". | yes |
| `%neoextras_booster_[booster]_world_queue_time_formatted%` | The total time of all of the world that the player is in's queued boosts, with smart formatting. If no boost is active, this returns "0 seconds". | yes |
| `%neoextras_booster_[booster]_world_[world]_queue_count%` | The amount of boosts queued for the target world. | no |
| `%neoextras_booster_[booster]_world_[world]_queue_next%` | The value of the target world's next queued booster. Returns "*" if there are no boosts queued. | no |
| `%neoextras_booster_[booster]_world_[world]_queue_next_percent%` | The value of the target world's next queued booster, as a percent. Returns "*" if there are no boosts queued. | no |
| `%neoextras_booster_[booster]_world_[world]_queue_next_time%` | The time left on the target world's next queued booster, as HH:MM:SS. If no boost is active, this returns "\*\*:\*\*:\*\*". | no |
| `%neoextras_booster_[booster]_world_[world]_queue_next_time_minutes%` | The time left on the target world's next queued booster, as MM:SS. If no boost is active, this returns "\*\*:\*\*". | no |
| `%neoextras_booster_[booster]_world_[world]_queue_next_time_minutes_only%` | The time left on the target world's next queued booster, as MM. If no boost is active, this returns "\*\*". | no |
| `%neoextras_booster_[booster]_world_[world]_queue_next_time_seconds%` | The time left on the target world's next queued booster, as SS. If no boost is active, this returns "\*\*". | no |
| `%neoextras_booster_[booster]_world_[world]_queue_next_time_formatted%` | The time left on the target world's next queued booster, with smart formatting. If no boost is active, this returns "0 seconds". | no |
| `%neoextras_booster_[booster]_world_[world]_queue_time%` | The total time of all of the target world's queued boosts, as HH:MM:SS. If no boost is active, this returns "\*\*:\*\*:\*\*". | no |
| `%neoextras_booster_[booster]_world_[world]_queue_time_minutes%` | The total time of all of the target world's queued boosts, as MM:SS. If no boost is active, this returns "\*\*:\*\*". | no |
| `%neoextras_booster_[booster]_world_[world]_queue_time_minutes_only%` | The total time of all of the target world's queued boosts, as MM. If no boost is active, this returns "\*\*". | no |
| `%neoextras_booster_[booster]_world_[world]_queue_time_seconds%` | The total time of all of the target world's queued boosts, as SS. If no boost is active, this returns "\*\*". | no |
| `%neoextras_booster_[booster]_world_[world]_queue_time_formatted%` | The total time of all of the target world's queued boosts, with smart formatting. If no boost is active, this returns "0 seconds". | no |

### Global Placeholders
All global placeholders do not require an online player to parse.
| Placeholder | Description |
|-|-|
| `%neoextras_booster_[booster]_global_temp%` | The active global boost. |
| `%neoextras_booster_[booster]_global_temp_percent%` | The active global boost, as a percent. |
| `%neoextras_booster_[booster]_global_has_temp%` | Whether or not the current global boost is equal to 1 in true/false notation. |
| `%neoextras_booster_[booster]_global_max_temp%` | The value of maximum-global-boost from the config. |
| `%neoextras_booster_[booster]_global_time_left%` | The time left on the most recent global booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as HH:MM:SS. If no boost is active, this returns "\*\*:\*\*:\*\*". |
| `%neoextras_booster_[booster]_global_time_left_minutes%` | The time left on the most recent global booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as MM:SS. If no boost is active, this returns "\*\*:\*\*". |
| `%neoextras_booster_[booster]_global_time_left_minutes_only%` | The time left on the most recent global booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as MM. If no boost is active, this returns "\*\*". |
| `%neoextras_booster_[booster]_global_time_left_seconds%` | The time left on the most recent global booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, as SS. If no boost is active, this returns "\*\*". |
| `%neoextras_booster_[booster]_global_time_left_formatted%` | The time left on the most recent global booster, except in stack types "ADD-BOOSTER" and "MULTIPLY-BOOSTER"; in which the booster with the lowest time is gotten, with smart formatting. If no boost is active, this returns "0 seconds". |


**Queue Placeholders**  
All placeholders below are for queue stack types only, and will return "No Queue." if the booster specified is not configured to be a queue stack type.

| Placeholder | Description |
|-|-|
| `%neoextras_booster_[booster]_global_queue_count%` | The amount of global boosts queued. |
| `%neoextras_booster_[booster]_global_queue_next%` | The value of the next queued global booster. Returns "*" if there are no boosts queued. |
| `%neoextras_booster_[booster]_global_queue_next_percent%` | The value of the next queued global booster, as a percent. Returns "*" if there are no boosts queued. |
| `%neoextras_booster_[booster]_global_queue_next_time%` | The time left on the next queued global booster, as HH:MM:SS. If no boost is active, this returns "\*\*:\*\*:\*\*". |
| `%neoextras_booster_[booster]_global_queue_next_time_minutes%` | The time left on the next queued global booster, as MM:SS. If no boost is active, this returns "\*\*:\*\*". |
| `%neoextras_booster_[booster]_global_queue_next_time_minutes_only%` | The time left on the next queued global booster, as MM. If no boost is active, this returns "\*\*". |
| `%neoextras_booster_[booster]_global_queue_next_time_seconds%` | The time left on the next queued global booster, as SS. If no boost is active, this returns "\*\*". |
| `%neoextras_booster_[booster]_global_queue_next_time_formatted%` | The time left on the next queued global booster, with smart formatting. If no boost is active, this returns "0 seconds". |
| `%neoextras_booster_[booster]_global_queue_time%` | The total time of all of the queued global boosts, as HH:MM:SS. If no boost is active, this returns "\*\*:\*\*:\*\*". |
| `%neoextras_booster_[booster]_global_queue_time_minutes%` | The total time of all of the queued global boosts, as MM:SS. If no boost is active, this returns "\*\*:\*\*". |
| `%neoextras_booster_[booster]_global_queue_time_minutes_only%` | The total time of all of the queued global boosts, as MM. If no boost is active, this returns "\*\*". |
| `%neoextras_booster_[booster]_global_queue_time_seconds%` | The total time of all of the queued global boosts, as SS. If no boost is active, this returns "\*\*". |
| `%neoextras_booster_[booster]_global_queue_time_formatted%` | The total time of all of the queued global boosts, with smart formatting. If no boost is active, this returns "0 seconds". |
***

# Default Boosters
### Catch Booster
ID: `catch`

Catch boosters change the chances of catching a Pokémon based on your total calculated boost. The booster takes the target Pokémon's catch rate and multiplies it by the player's total boost.

**Extra Settings:**
| Setting | Description | Possible Values | Default |
|-|-|-|-|
| `catch-charm-multiplier` | The catch boost that catching charm provides to the catch rate. This is not normal function, but I decided to add the option. | [Double] | 1.0 |
| `affects-raids` | Whether or not the catch booster affects raid catch rates. | true/false | true |

**Extra Placeholders:**
| Placeholder | Description | Requires Player |
|-|-|-|
| `%neoextras_booster_catch_player_charm_boost%` | The value of the player's charm boost from the config. Returns "1" if the player does not have the catching charm active. | true |
| `%neoextras_booster_catch_player_charm_boost_percent%` | The value of the player's charm boost from the config, as a percent. Returns "0" if the player does not have the catching charm active. | true |
| `%neoextras_booster_catch_player_has_charm%` | Whether or not the player has the catching charm active, in true/false notation. | true |

### Egg Steps Booster
ID: `eggsteps`

The egg steps booster completely changes how Pixelmon calculates egg steps for the sake of cleaner numbers and more useful boosters. Normally, Pixelmon calculates egg steps like the mainline Pokémon games; when an egg cycle is complete, if the player has an egg hatch boosting ability, then skip an entire egg cycle, unless the egg cycle is 1. NeoExtras changes egg cycles to never skip, and instead just gives extra steps per step. This change is reflected by anything that gets egg steps, like [PixelmonExtension](https://github.com/Neovitalism/PixelmonExtension). The ability booster is still only given once if the player has a boosted ability in their party.

**Extra Settings:**
| Setting | Description | Possible Values | Default |
|-|-|-|-|
| `ability-booster` | The boost that having a Pokémon with a boosted ability provides. | [Double] | 2.0 |
| `boosted-abilities` | A list of abilities that boost egg steps. This was added so people can add custom abilities that boost egg steps. | A list of boosted abilities | FlameBody, MagmaArmor, SteamEngine |

**Extra Placeholders:**
| Placeholder | Description | Requires Player |
|-|-|-|
| `%neoextras_booster_eggsteps_player_ability_boost%` | The value of the player's ability boost. Returns "1" if the player has no Pokémon in their party with a boosted ability. | true |
| `%neoextras_booster_eggsteps_player_ability_boost_percent%` | The value of the player's ability boost, as a percent. Returns "0" if the player has no Pokémon in their party with a boosted ability. | true |
| `%neoextras_booster_eggsteps_player_has_ability%` | Whether or not the player has a Pokémon with a boosted ability in their party, in true/false notation. | true |
| `%neoextras_booster_eggsteps_player_boosted_ability%` | The name of the first ability triggering the ability boost in the player's party. Returns "None" if one does not exist. | true |
| `%neoextras_booster_eggsteps_player_boosted_ability_pokemon%` | The species name of the first Pokémon triggering the ability boost in the player's party. Returns "None" if one does not exist. | true |
| `%neoextras_booster_eggsteps_player_boosted_ability_pokemon_nickname%` | The nickname of the first Pokémon triggering the ability boost in the player's party. Returns "None" if one does not exist. | true |

### Experience Booster
ID: `experience`

Experience boosters multiply the amount of experience gained by the player's total multiplier.

**Extra Settings:**
| Setting | Description | Possible Values | Default |
|-|-|-|-|
| `exp-charm-multiplier` | The experience boost that the exp charm provides. | [Double] | 2.0 |
| `affects-candies` | Whether or not the experience booster affects experience gained by candies. | true/false | false |
| `affects-curries` | Whether or not the experience booster affects experience gained by curries. | true/false | false |

**Extra Placeholders:**
| Placeholder | Description | Requires Player |
|-|-|-|
| `%neoextras_booster_experience_player_charm_boost%` | The value of the player's charm boost from the config. Returns "1" if the player does not have the exp charm active. | true |
| `%neoextras_booster_experience_player_charm_boost_percent%` | The value of the player's charm boost from the config, as a percent. Returns "1" if the player does not have the exp charm active. | true |
| `%neoextras_booster_experience_player_has_charm%` | Whether or not the player has the exp charm active, in true/false notation. | true |

### Hidden Ability Booster
ID: `hidden-ability`

Hidden ability boosters boost the chance that spawns assigned to the player are hidden ability.

**Extra Settings:**
| Setting | Description | Possible Values | Default |
|-|-|-|-|
| `hidden-ability-rate` | The base rate in which Pokémon are hidden ability. | [Double] | The default value is grabbed from Pixelmon's spawning.yml config the first time that NeoExtras is loaded. I do this for convenience, to be all in one place. |
| `weak-lure-multiplier` | The hidden ability boost that weak hidden ability lures provide. | [Double] | 1.22 |
| `strong-lure-multiplier` | The hidden ability boost that strong hidden ability lures provide. | [Double] | 1.73 |
| `affects-legendaries` | Whether or not legendary Pokémon are affected by the hidden ability booster. | true/false | true |
| `affects-summons` | Whether or not summoned Pokémon are affected by the hidden ability booster. | true/false | true |

**Extra Placeholders:**
| Placeholder | Description | Requires Player |
|-|-|-|
| `%neoextras_booster_hidden-ability_player_lure_boost%` | The value of the player's lure boost from the config. Returns "1" if the player does not have a hidden ability lure. | true |
| `%neoextras_booster_hidden-ability_player_lure_boost_percent%` | The value of the player's lure boost from the config, as a percent. Returns "1" if the player does not have a hidden ability lure. | true |
| `%neoextras_booster_hidden-ability_player_has_lure%` | Whether or not the player has a hidden ability lure active, in true/false notation. | true |
| `%neoextras_booster_hidden-ability_player_rate%` | The player's calculated hidden ability rate. | true |
| `%neoextras_booster_hidden-ability_player_roll%` | Rolls the chance that a Pokémon is hidden ability, in true/false notation. | true |

### IV Booster
ID: `iv`

IV boosters multiply a set amount of random IVs by the player's total boost.

**Extra Settings:**
| Setting | Description | Possible Values | Default |
|-|-|-|-|
| `ivs-to-manipulate` | The amount of random IVs to manipulate on a Pokémon. | 1/2/3/4/5/6 | 6 |
| `affects-legendaries` | Whether or not legendary Pokémon are affected by the IV booster. | true/false | true |
| `affects-summons` | Whether or not summoned Pokémon are affected by the IV booster. | true/false | true |
| `affects-eggs` | Whether or not egg IVs are manipulated when the daycare timer has completed. | true/false | true |

### Legendary Booster
ID: `legendary`

Legendary boosters function a lot differently from the other boosters in the sense that global, worldly, and player boosters all do different things. Global boosters directly multiply the base legendary chance that a legendary spawn succeeds by the global booster. This altered value is visible in the Pixelmon command "/checkspawns legendary". If the spawn succeeds, then NeoExtras proceeds to take over the player choice. Firstly, each world is weighted by taking every player in the world, adding all of their player boosts together, then multiplying that by the worldly booster. After a world is randomly chosen based on those weights, all players in that world are weighted by their player boost directly, and a random player is chosen based on those weights. When [AFK spawn disabling](https://github.com/Neovitalism/NeoExtras-Wiki/wiki/Miscellaneous-Features#AFK-Spawn-Disabler) "all-spawns", "pokemon", or "legendaries" is on, AFK players are not counted in the world or player calculation at all.

**Extra Settings:**  
The default setting "global-personal-stack-type" is removed, as the combined value goes unused.
| Setting | Description | Possible Values | Default |
|-|-|-|-|
| `legendary-chance` | The base chance that a legendary spawn occurs. | [Double] | The default value is grabbed from Pixelmon's spawning.yml config the first time that NeoExtras is loaded. I do this for convenience, to be all in one place. |

**Extra Placeholders:**  
The placeholders `%neoextras_booster_legendary_player_multiplier%` and `%neoextras_booster_legendary_player_multiplier_percent%` are removed as the value goes unused.
| Placeholder | Description | Requires Player |
|-|-|-|
| `%neoextras_booster_legendary_global_spawn_chance%` | The legendary spawn chance, shown in checkspawns legendary. | true |

### Shiny Booster
ID: `shiny`

Shiny boosters manipulate the chance that spawns assigned to the player are shiny.

**Extra Settings:**
| Setting | Description | Possible Values | Default |
|-|-|-|-|
| `shiny-rate` | The base rate in which Pokémon are shiny. | [Double] | The default value is grabbed from Pixelmon's spawning.yml config the first time that NeoExtras is loaded. I do this for convenience, to be all in one place. |
| `shiny-charm-multiplier` | The shiny boost that the shiny charm provides. | [Double] | 2.0 |
| `masuda-method-multiplier` | The shiny boost that using 2 Pokémon with different OTs when breeding provides. | [Double] | 2.0 |
| `weak-lure-multiplier` | The shiny boost that weak shiny lures provide. | [Double] | 1.22 |
| `strong-lure-multiplier` | The shiny boost that strong shiny lures provide. | [Double] | 1.73 |
| `affects-legendaries` | Whether or not legendary Pokémon are affected by the shiny booster. | true/false | true |
| `affects-summons` | Whether or not summoned Pokémon are affected by the shiny booster. | true/false | true |
| `affects-eggs` | Whether or not eggs are affected by the shiny booster when the daycare timer has completed. If this value is true, this fixes the Pixelmon bug in which shiny Pokémon are visible in the preview Pokémon screen in the daycare. | true/false | true |
| `shiny-patching` | A list in which alternate shiny palettes can be defined to make sure Pokémon get the correct shiny palette. | A list of alternate shiny palettes, formatted as "[paletteName]:[shinyPaletteName]" | "paletteName": "shinyPaletteName" |

**Extra Placeholders:**
| Placeholder | Description | Requires Player |
|-|-|-|
| `%neoextras_booster_shiny_player_charm_boost%` | The value of the player's charm boost from the config. Returns "1" if the player does not have the shiny charm active. | true |
| `%neoextras_booster_shiny_player_charm_boost_percent%` | The value of the player's charm boost from the config, as a percent. Returns "1" if the player does not have the shiny charm active. | true |
| `%neoextras_booster_shiny_player_lure_boost%` | The value of the player's lure boost from the config. Returns "1" if the player does not have a shiny lure. | true |
| `%neoextras_booster_shiny_player_lure_boost_percent%` | The value of the player's lure boost from the config, as a percent. Returns "1" if the player does not have a shiny lure. | true |
| `%neoextras_booster_shiny_player_has_charm%` | Whether or not the player has the shiny charm active, in true/false notation. | true |
| `%neoextras_booster_shiny_player_has_lure%` | Whether or not the player has a shiny lure active, in true/false notation. | true |
| `%neoextras_booster_shiny_player_rate%` | The player's calculated shiny rate. | true |
| `%neoextras_booster_shiny_player_roll%` | Rolls the chance that a Pokémon is shiny, in true/false notation. | true |

***

# Lang

Lang for boosters is completely done programmatically for every booster. Some messages go unused during certain [Stack Types](#Stack-Types).

Each section comes with the 3 types, "personal", "world", and "global", used for their corresponding targets in booster messages. Personal messages are only sent to the player, while world and global messages are sent to everyone.

### Basic Keys
There are 5 basic keys in total, anything not in this group attempts to be parsed as a time key.
| Key | Description | Used In |
|-|-|-|
| "start" | The message sent when the booster starts. In some stack types, such as `QUEUE`, this may not occur instantly. If "priority-takeover" is fired, then "start" will not. | ALL |
| "time-added" | The message sent when time has been added to a booster. | `TIME` `TIME-QUEUE` `PRIORITIZED-TIME` `PRIORITIZED-QUEUE` |
| "queue-added" | The message sent when a booster is added to the queue. | `QUEUE` `TIME-QUEUE` `PRIORITIZED-QUEUE` |
| "priority-takeover" | The message sent when a booster stronger than the active one is activated. | `PRIORITIZED` `PRIORITIZED-TIME` `PRIORITIZED-QUEUE` |
| "expire" | The message sent when a booster expires. | ALL |

### Time Keys
There are 6 time keys by default, "5-minutes", "1-minute", "5-seconds", "3-seconds", "2-seconds", and "1-second". The times given pertain to the amount of time left on the booster, and are sent when the booster reaches that amount of time left. Boosters will only use time keys that are at least 1 second in front of the time given to the booster. For example, a "5m" booster would not fire the "5-minutes" message, but a "5m1s" would.

You can create an infinite amount of time keys. Time keys should formatted as such: a number, a dash, then a time identifier. Time identifiers are "hours", "minutes", and "seconds". The last "s" is optional in each time identifier, and only possible because I didn't like staring at "5-minute" as a time key. If you really want to, putting "5-minute" is still read correctly.

### Lang Placeholders
These are the placeholders available in booster messages.

| Placeholder | Description | Available In |
|-|-|-|
| `{multiplier}` | The value of the boost. | ALL |
| `{multiplier-percent}` | The value of the boost, as a percent. | ALL |
| `{world}` | The name of the world the boost happened for. | World Messages |
| `{time}` | The time left on the booster with smart formatting. | ALL |
| `{cause}` | The cause of the booster that's been appended onto the command. If no cause is given, then this replaces with the command sender's name. | ALL |
| `{time-cause}` | The {cause} of adding time to the boost. | "time-added" |
| `{time-added}` | The amount of time added to the boost. | "time-added" |
| `{multiplier-other}` | The {multiplier} of the booster that's been overtaken. | "priority-takeover" |
| `{multiplier-percent-other}` | The {multiplier-percent} of the booster that's been overtaken. | "priority-takeover" |
| `{time-other}` | The {time} of the booster that's been overtaken. | "priority-takeover" |
| `{cause-other}` | The {cause} of the booster that's been overtaken. | "priority-takeover" |
| `{n}` | Changes to either an empty space or n based on whether a vowel is after a space. | ALL |
| `{s}` | Changes to either `'s` or `'` based on the letter before being an s or not. | ALL |

### Discord Messages
Most world and global keys have a discord message by default. All placeholders above are available in discord messages. Personal messages do not have a discord option. Discord messages are better explained [here]().

***