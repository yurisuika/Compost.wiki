### How does Compost Work?

Compost 3.x has done away with the former "Composition" system to make use of a vanilla feature, loot tables!

You may find the the compost loot table under `/data/compost/loot_table/composters/compost.json` (`/data/compost/loot_tables/composters/compost.json` before 1.21). The compost loot table may be overwritten with a data pack to be customized!

***

### Loot Table Parameters

The composter's loot table supports the vanilla `minecraft:origin` parameter. Conditions that uses this parameter can also work with a Compost loot table. This means you can make your compost vary based on things such as location and weather (`minecraft:location_check` and `minecraft:weather_check`, respectively)! The built-in data showcases some ways you can use this.

As well, Compost's own `compost:compostables` parameter offers the exclusive ability to generate compost based on the compostables added. This parameter is a list of ItemStacks that is fed all of the compostables added to the composter.

***

### Loot Table Conditions

In the loot table, the `compost:match_compostable` condition runs a check to see if one of the configured items is in the `compost:compostables` parameter. This takes in an `items` (`item` in 1.16) predicate, so it supports using tags as well as plain items!

`match:compstable` now also has an optional predicate `mode`! This allows you to change the behavior of `match_compostable`. There are four options:
- `any`: Requires at least one match. Default.
- `any_only`: Requires at least one match, nothing extra.
- `all`: Requires all match.
- `all_only`: Requires all match, nothing extra. This is an exact match.

`any` is the default, so, as it is an optional predicate, you can leave this out of your loot table condition if you only want the loosest matching.

****

### Example Custom Data

Here is an example of some simple data that shows a progressive increase in the strictness of `compost:match_compostable`'s `mode` parameter as working in 26.4. Please note that this varies based on version.

```json
{
  "type": "compost:composter",
  "pools": [
    {
      "entries": [
        {
          "type": "minecraft:item",
          "condition": {
            "type": "compost:match_compostable",
            "predicate": {
              "items": [
                "minecraft:apple",
                "minecraft:potato",
                "minecraft:carrot"
              ]
            },
            "mode": "any"
          },
          "name": "minecraft:rooted_dirt"
        }
      ],
      "rolls": 1
    },
    {
      "entries": [
        {
          "type": "minecraft:item",
          "condition": {
            "type": "compost:match_compostable",
            "predicate": {
              "items": [
                "minecraft:apple",
                "minecraft:potato",
                "minecraft:carrot"
              ]
            },
            "mode": "any_only"
          },
          "name": "minecraft:coarse_dirt"
        }
      ],
      "rolls": 1
    },
    {
      "entries": [
        {
          "type": "minecraft:item",
          "condition": {
            "type": "compost:match_compostable",
            "predicate": {
              "items": [
                "minecraft:apple",
                "minecraft:potato",
                "minecraft:carrot"
              ]
            },
            "mode": "all"
          },
          "name": "minecraft:dirt"
        }
      ],
      "rolls": 1
    },
    {
      "entries": [
        {
          "type": "minecraft:item",
          "condition": {
            "type": "compost:match_compostable",
            "predicate": {
              "items": [
                "minecraft:apple",
                "minecraft:potato",
                "minecraft:carrot"
              ]
            },
            "mode": "all_only"
          },
          "name": "minecraft:farmland"
        }
      ],
      "rolls": 1
    }
  ],
  "random_sequence": "compost:composters/compost"
}
```

Try it for yourself! You'll see how your output varies based on whether you have some or all of the listed items, and if you end up putting something else in as well!