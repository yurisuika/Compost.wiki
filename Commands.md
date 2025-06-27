### Commands

These are Compost's commands and what they control.

#### Config

* `/compost config reload`

  * Reloads the config.

* `/compost config reset`

  * Resets the config to its default values. Use with caution!

#### Composition

* `/compost composition query [<name>]`

  * Queries the compositions and outputs their configurations. Optionally can query a specific composition.

* `/compost composition add <name> <item> [<chance> <min> <max>] [<world>]`

  * Adds a composition to the config. Optionally, you may specify the chance and min/max count. Optionally, you may specify a world, otherwise the set is left empty (and thus the composition is used globally)!

    * **name** : A string value of the composition name.

    * **item** : A string value of the item and optional NBT data.

    * **chance** : A double value of the chance to generate the item.

    * **min** : An integer value of the minimum count of the itemstack.

    * **max** : An integer value of the maximum count of the itemstack.

    * **world** : A string value of the world which the composition may be used in.

* `/compost composition remove <name>`

  * Removes the selected composition from the config.

    * **name** : A string value of the composition name.

* `/compost composition modify <name> compost item <item>`

  * Modifies the item of the compost for the specified composition.

    * **name** : A string value of the composition name.

    * **item** : A string value of the item and optional NBT data.

* `/compost composition modify <name> compost chance <chance>`

  * Modifies the chance of the compost for the specified composition.

    * **name** : A string value of the composition name.

    * **chance** : A double value of the chance to generate the item.

* `/compost composition modify <name> compost count min <min>`

  * Modifies the min count of the compost for the specified composition.

    * **name** : A string value of the composition name.

    * **min** : An integer value of the minimum count of the itemstack.

* `/compost composition modify <name> compost count max <max>`

  * Modifies the max count of the compost for the specified composition.

    * **name** : A string value of the composition name.

    * **max** : An integer value of the maximum count of the itemstack.

* `/compost composition modify <name> worlds add [<world>]`

  * Adds a world to the worlds set for the specified composition. Optionally you may specify a world, otherwise the current world is added.

    * **name** : A string value of the composition name.

    * **world** : A string value of the world which the composition may be used in.

* `/compost composition modify <name> worlds remove [<world>]`

  * Removes a world from the worlds set for the specified composition. Optionally you may specify a world, otherwise the current world is removed.

    * **name** : A string value of the composition name.

    * **world** : A string value of the world which the composition may be used in.