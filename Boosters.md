***

# Overview
Boosters do exactly as their name implies; they boost rates, chances, or values. Boosters typically follow the default config settings, which are all explained below. There are currently 7 built-in boosters by default: [catch](#catch-booster), [eggsteps](#egg-steps-booster), [experience](#experience-booster), [hiddenability](#hidden-ability-booster), [iv](#iv-booster), [legendary](#legendary-booster), and [shiny](#shiny-booster). Each booster is further explained in it's corresponding section, found by clicking on the name in the previous sentence. To see how to start, stop, and list boosts, click [here](). More boosters can be added through the API, found [here]().

Fun Fact: There is no default config for boosters, or their lang file. All configs to do with boosters are done programmatically.

***

# General Settings

The settings found present in nearly every booster. Some boosters may have extra settings. See the respective booster category for settings not found here.

| Setting | Description | Possible Values | Default |
|-|-|-|-|
| `enabled` | Whether or not the booster is enabled, and calculations are handled by NeoExtras. | true, false | true |
| `stack-type` | How boosters of the same type work with each other. | [StackType](#Stack-Types) | "NONE" |
| `global-personal-stack-type` | How global and personal boosters stack with each other. | [ExtraStackType](#Extra-Stack-Types) | "MULTIPLY" |
| `permanent-temporary-stack-type` | How permanent and temporary boosters stack together. | [ExtraStackType](#Extra-Stack-Types) | "MULTIPLY" |
| `permanent-world-boosters` | Permanent world boosts by world name. | | When the config is generated, this section populates with all worlds set to a 1.0 boost. |
| `max-world-boost` | The highest boost a world boost can achieve. | [Integer] | 1000.0 |
| `max-global-boost` | The highest boost a global boost can achieve. | [Integer] | 1000.0 |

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

## Extra Stack Types
| ExtraStackType | Desctription |
|-|-|
| "ADD" | Adds the values together. |
| "MULTIPLY" | Multiplies the values together. |

***

# Default Boosters
The boosters NeoExtras comes with, built-in.
### Catch Booster

### Egg Steps Booster

### Experience Booster

### Hidden Ability Booster

### IV Booster

### Legendary Booster

### Shiny Booster

***

**This wiki is in progress, it may not have everything you're looking for.**