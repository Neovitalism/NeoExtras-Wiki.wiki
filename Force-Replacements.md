***

# Overview
Force Replacements are regex replacers that replace any text after everything else has parsed their placeholders. These allow you to change specific placeholder outputs and more to be exactly how you'd like it to look. These replacements go in `lang/force-replacements.yml`. Infinite force replacements are allowed.

## Default Replacements
These are the replacements found in the `lang/force-replacements.yml` file when it generates, and what they do.
| Key | Value | What It Does |
|-|-|-|
| `\{prefix}` | `'&#696969[&#6722acN&#793ea5e&#8a599fo&#9c7598E&#ae9191x&#bfac8at&#d1c884r&#e2e37da&#f4ff76s&#696969]&f'` | Replaces the prefix in most lang messages. |
| `'[a-zA-Z_]*/DIM-1'` | `the Nether` | Makes sure the nether dimension displays properly. |
| `'[a-zA-Z_]*/DIM1'` | `the End` | Makes sure the end dimension displays properly. |
| `' in a The End biome'` | `''` | Removes "The End" biome from messages, since the dimension name is the same. |
| `'[a-zA-Z_]*/pixelmon/ultra_space'` | `Ultra Space` | Makes sure the ultra space dimension displays properly. |
| `'[a-zA-Z_]*/pixelmon/drowned_world'` | `Drowned World` | Makes sure the drowned world dimension displays properly. |
| `'(<newline>)?&3Form: &7None'` | `''` | Removes the form line in the default broadcast hovers and tracker lore if the pokémon's form is it's default form. |
| `'(<newline>)?&3Palette: &7None'` | `''` | Removes the palette line in the default broadcast hovers and tracker lore if the pokémon has no palette. |
| `'Types: (&7[a-zA-Z]*)&3\/&7None'` | `'Type: $1'` | Changes the "Types:" line in default broadcast hovers and tracker lore to "Type:" if the pokémon only has one type. |
| `ExampleTrainer` | `the example trainer` | Changes "ExampleTrainer" to "the example trainer" for battlesim messages. |
| `ExampleWild` | `the example wild pok\u00e9mon` | Changes "ExampleWild" to "the example wild pokémon" for battlesim messages. |
| `pixelmon\Spalette\Sexample` | `Example` | Changes an example palette lang key to "Example". |

***