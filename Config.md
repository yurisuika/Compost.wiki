### Config Options

These are Compost's config options and what they control.

#### Compositions

The composition is the whole of an entry to generate compost. This is a map of compositions, each with a unique name that you provide!

#### Compost

The configuration for the compost to generate. You may have as many entries as you like, but be aware of the hopper extraction bottleneck.

1. _Item_: A string value of the item. This is done in the standard _namespace:item_ format and can contain NBT data as well.
2. _Chance_: A double value of the chance that the item is generated. This may be from 0.0 to 1.0. Each chance is individual to the entry and is not a sum total amongst all entries.
3. _Count_: An object that contains two int values.

#### Count

The count range of the itemstack. A random value within this range is selected when the compost is generated.

1. _Min_: An integer value of the minimum count of items to receive. This can be from 0 to 64, and must be equal to or less than the maximum and equal to or less than the max vanilla stack size.
2. _Max_: An integer value of the maximum count of items to receive. This can be from 1 to 64, and must be equal to or greater than the minimum and equal to or less than the max vanilla stack size.

#### Worlds

A set of world names that act to limit which worlds the composition will be used in. If this set is empty, the composition will be used globally!

***

### Default Config

Here is an example of the default config.

```json
{
  "compositions": {
    "compost": {
      "compost": {
        "item": "minecraft:dirt",
        "chance": 1.0,
        "count": {
          "min": 1,
          "max": 1
        }
      },
      "worlds": []
    },
    "vanilla": {
      "compost": {
        "item": "minecraft:bone_meal",
        "chance": 1.0,
        "count": {
          "min": 1,
          "max": 1
        }
      },
      "worlds": []
    }
  }
}
```

***

### Customized Config

Compost will automatically correct discrepancies in regards to the chance and count range. Be sure to break out your quotation marks!

You may use spaces in your composition names, but be aware that you will need to manually add in quotation marks when managing those compositions with commands in-game!

Here is an example of a customized config.

```json
{
  "compositions": {
    "crunchy": {
      "compost": {
        "item": "minecraft:stick{Enchantments:[{id:\"knockback\",lvl:2}]}",
        "chance": 1.0,
        "count": {
          "min": 1,
          "max": 4
        }
      },
      "worlds": []
    },
    "BOOM": {
      "compost": {
        "item": "minecraft:gunpowder[minecraft:custom_name='{\"extra\":[{\"italic\":false,\"text\":\"Sulfur\"}],\"text\":\"\"}']",
        "chance": 0.35,
        "count": {
          "min": 2,
          "max": 7
        }
      },
      "worlds": [
        "TNTland",
        "New World"
      ]
    },
    "compost": {
      "compost": {
        "item": "farmersdelight:organic_compost",
        "chance": 1.0,
        "count": {
          "min": 1,
          "max": 1
        }
      },
      "worlds": [
        "Modpack World"
      ]
    }
  }
}
```