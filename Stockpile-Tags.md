# Overview
The namespace is always `moreblox` for these tags. I have added support for bundling similar resources into the modification like `oak wood` or `stripped birch logs` that are similar to the vanilla ones that can be added to existing stockpiles.

# Item tags
## Main resource tag
This tag is used for testing if the resources are supported in the modification. If it's not found it will drop the item from the block's inventory upon the first tick update.
| Added | Resource | Tag |
| --- | --- | --- |
| 2.0.0 | All Resources | stockpile/resources |

## Group resource tags
These tags are used for grouping resources together things like all logs or planks. It is used in tests for making procedures shorter.
| Added | Resource | Tag |
| --- | --- | --- |
| 2.0.0 | All Log Resources | stockpile/resource/logs |

## Specific resource tags
These tags are used for mechanics for the stockpiles as well as sever other tests that the block update tick uses in other procedures.

### Logs and stems
| Added | Resource | Tag |
| --- | --- | --- |
| 2.0.0 | Oak Logs | stockpile/resource/oak_log |
| 2.0.0 | Oak Wood | stockpile/resource/oak_wood |
| 2.0.0 | Stripped Oak Logs | stockpile/resource/stripped_oak_log |
| 2.0.0 | Stripped Oak Wood | stockpile/resource/stripped_oak_wood |
| 2.0.0 | Spruce Logs | stockpile/resource/spruce_log |
| 2.0.0 | Spruce Wood | stockpile/resource/spruce_wood |
| 2.0.0 | Stripped Spruce Logs | stockpile/resource/stripped_spruce_log |
| 2.0.0 | Stripped Spruce Wood | stockpile/resource/stripped_spruce_wood |
| 2.0.0 | Birch Logs | stockpile/resource/birch_log |
| 2.0.0 | Birch Wood | stockpile/resource/birch_wood |
| 2.0.0 | Stripped Birch Logs | stockpile/resource/stripped_birch_log |
| 2.0.0 | Stripped Birch Wood | stockpile/resource/stripped_birch_wood |
| 2.0.0 | Jungle Logs | stockpile/resource/jungle_log |
| 2.0.0 | Jungle Wood | stockpile/resource/jungle_wood |
| 2.0.0 | Stripped Jungle Logs | stockpile/resource/stripped_jungle_log |
| 2.0.0 | Stripped Jungle Wood | stockpile/resource/stripped_jungle_wood |
| 2.0.0 | Acacia Logs | stockpile/resource/acacia_log |
| 2.0.0 | Acacia Wood | stockpile/resource/acacia_wood |
| 2.0.0 | Stripped Acacia Logs | stockpile/resource/stripped_acacia_log |
| 2.0.0 | Stripped Acacia Wood | stockpile/resource/stripped_acacia_wood |