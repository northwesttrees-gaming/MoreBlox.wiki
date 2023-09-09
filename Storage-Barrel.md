# Description
The storage barrel is made for (loose/bulk goods). Things such as raw crops like potatoes or carrots, ores such as raw iron, or dust and small goods such as sugar, glowstone dust or other small contents that might be suited for barrel storage.

## Block States
Each type has two versions (open and closed).
- **Resource** - *(The item that can be stored)*
- **Added** - *(When the resource block was added)*
- **Updated** - *(When changes were made to the block)*
- **Light** - *(If the block gives off light)*
- **Attracted** - *(The entity attracted to the block)*
- **Explodable** - *(If the block can be ignited)*
- **Glint** - *(If the block has a glint effect)*
- **Breedable** - *(Animals that are supported for breeding mode)*

| Resource | Added | Updated | Light | Attracted | Explodeable | Glint | Breedable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Apple | 2.0.0 | 2.0.0 | | | | | |
| Baked Potato | 2.0.0 | 2.0.0 | | | | | |
| Beetroot | 2.0.0 | 2.0.0 | | | | | Pig |
| Bonemeal | 2.0.0 | 2.0.0 | | | | | |
| Carrot | 2.0.0 | 2.0.0 | | Rabbit | | | Pig, Rabbit |
| Cocoa Bean | 2.0.0 | 2.0.0 | | | | | |
| Empty | 2.0.0 | 2.0.0 | | | | | |
| Enchanted Golden Apple | 2.0.0 | 2.0.0 | | | | Open | |
| Feather | 2.0.0 | 2.0.0 | | | | | |
| Flint | 2.0.0 | 2.0.0 | | | | | |
| Glow Berry | 2.0.0 | 2.0.0 | Open | Foxes | | | Fox |
| Glow Ink Sac | 2.0.0 | 2.0.0 | Open | | | | |
| Glowstone Dust | 2.0.0 | 2.0.0 | Open | | | | |
| Golden Apple | 2.0.0 | 2.0.0 | | | | | |
| Golden Carrot | 2.0.0 | 2.0.0 | | | | | Donkey, Horse, Rabbit |
| Gunpowder | 2.0.0 | 2.0.0 | | | Open | | |
| Honeycomb | 2.0.0 | 2.0.0 | | | | | |
| Ink Sac | 2.0.0 | 2.0.0 | | | | | |
| Kelp | 2.0.0 | 2.0.0 | | | | | |
| Poisonous Potato | 2.0.0 | 2.0.0 | | | | | |
| Potato | 2.0.0 | 2.0.0 | | | | | Pig |
| Raw Copper | 2.0.0 | 2.0.0 | | | | | |
| Raw Gold | 2.0.0 | 2.0.0 | | | | | |
| Raw Iron | 2.0.0 | 2.0.0 | | | | | |
| Redstone Dust | 2.0.0 | 2.0.0 | | | | | |
| Slime | 2.0.0 | 2.0.0 | | | | | Frog |
| Sugar | 2.0.0 | 2.0.0 | | | | | |
| Sweet Berries | 2.0.0 | 2.0.0 | | Foxes | | | Fox |
| Wheat | 2.0.0 | 2.0.0 | | | | | Cow, Goat, Llama, Mooshroom, Sheep |

## MoreBlox Tags
| Name | Block | Item | Entity | Notes |
| --- | --- | --- | --- | --- |
| barrels | X | X | | Block tag is used for right-click mechanics. Used to assign NBT variables when the block is placed. |
| barrels/mechanics/igniter | | X | | Used in the right click procedure for explosion |
| empty | | | X | An empty tag used for disabling entity mechanics |
| barrels/attracted/berries | | | X | Used to attract foxes to the open berry blocks |
| barrels/attracted/carrots | | | X | Used to attract rabbits to the open berry blocks |
| barrels/breeding/wheat | | | X | Used for breeding animals that use wheat for breeding |
| barrels/allowed_items | | X | | Supported items for the barrel inventory |

## Config Files
| Name | Path | Use |
| --- | --- | --- |
| barrels.json | game_dir/config/moreblox/ | Config file that can be edited to add custom barrels |

## NBT Variables
### Block
| Name | Type | Use |
| --- | --- | --- |
| isOpen | Logic | Keeps track if the block is open or closed |
| breedingEnabled | Logic | Will keep track if the block is set to breed mode |
| type | String | Uses the "id" entry in the config file to set the block type |
| name | String | Used in the GUI block name stores the localization path for the block |
| attractTimer | Number | The timer that controls when entities should come to the block |
| breedTimer | Number | The timer that controls the delay between breeding times |
| explodePower | Number | The amount of power the block can explode with |