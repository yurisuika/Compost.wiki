**Shuffle**

The _shuffle_ option allows or disallows automatic entry shuffling for when a hopper attempts to extract from a composter. The reason for this is that there are but 5 slots in a hopper inventory, and currently the composter must output its entire inventory at once. The hopper extracts each inventory item sequentially, so configurations with entry pools of greater than 5 different items may see all items have a chance to extract when set to _true_. You can do some unintended tricks with this when set to _false_, like adding entries for air near the start so hoppers cannot extract other items that you intend only manual extraction to receive.

***

**Items**

The bulk of the config is under the _items_ option. This is where all of the item entries are contained; each group contains 4 values that you must enter. You may have as many entries as you like, but be aware of the hopper extraction bottleneck.

1. _Item_: A string value of the item. This is done in the standard _namespace:item_ format and can contain NBT data as well.
2. _Chance_: A double value of the chance that the item is generated. This may be from 0.0 to 1.0. Each chance is individual to the entry and is not a sum total amongst all entries.
3. _Min_: An integer value of the minimum count of items to receive. This can be from 0 to 64, and must be equal to or less than the maximum and equal to or less than the max vanilla stack size.
4. _Max_: An integer value of the maximum count of items to receive. This can be from 1 to 64, and must be equal to or greater than the minimum and equal to or less than the max vanilla stack size.

***

Compost will automatically correct discrepancies in regards to the chance and count range. Be sure to break out your quotation marks (see the pumpkin pie entry below)! Here is an example of a customized config.

```json
{
  "shuffle": true,
  "items": [
    {
      "item": "minecraft:apple",
      "chance": 1.0,
      "min": 1,
      "max": 1
    },
    {
      "item": "minecraft:cookie",
      "chance": 1.0,
      "min": 2,
      "max": 4
    },
    {
      "item": "minecraft:pumpkin_pie{Enchantments:[{id:\"knockback\",lvl:2}]}",
      "chance": 0.25,
      "min": 1,
      "max": 1
    }
  ]
}
```