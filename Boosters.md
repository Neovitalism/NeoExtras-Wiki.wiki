# Overview
Boosters do exactly as their name implies; they boost rates, chances, or values. Boosters typically follow the default config settings, which are all explained below. There are currently 7 built-in boosters by default: [catch](), [eggsteps](), [experience](), [hiddenability](), [iv](), [legendary](), and [shiny](). Each booster is further explained in it's corresponding section, found by clicking on the name in the previous sentence. To see how to start, stop, and list boosts, click [here](). More boosters can be added through the API, found [here]().

Fun Fact: There is no default config for boosters, or their lang file. All configs to do with boosters are done programmatically.

***

# General Settings
| Setting | Description | Possible Values | Default |
|-|-|-|-|
| `enabled` | Whether or not the booster is enabled, and calculations are handled by NeoExtras. | true, false | true |
| `stack-type` | How boosters of the same type work with each other. | [StackType]() | StackType.NONE |
| `global-personal-stack-type` | How global and personal boosters stack with each other. | [ExtraStackType]() | ExtraStackType.MULTIPLY |
| `permanent-world-boosters` | Permanent world boosts by world name. | | When the config is generated, this section populates with all worlds set to a 1.0 boost. |
| `max-world-boost` | The highest boost a world boost can achieve. | [Integer] | 1000.0 |
| `max-global-boost` | The highest boost a global boost can achieve. | [Integer] | 1000.0 |

Permanent player boosts are given via the meta permission `neoextras.booster.[Booster]`.  
Player boosts are not capped by config, but instead capped via the meta permission `neoextras.booster.[Booster].maxboost`.

**This wiki is in progress, it may not have everything you're looking for.**