### Commands

These are Compost's commands and what they control.

#### Config

* `/compost config reload`

  * Reloads the config.

* `/compost config reset`

  * Resets the config to its default values. Use with caution!

#### Groups

* `/compost produce query`

  * Queries a list of the produce entries for the currently loaded world in an sequential format.

* `/compost produce add <item> <chance> <min> <max>`

  * Adds a produce entry to the end of the config for the currently loaded world.

    * **item** : A string value of the item and optional NBT data.

    * **chance** : A double value of the chance to generate the item.

    * **min** : An integer value of the minimum count of the itemstack.

    * **max** : An integer value of the maximum count of the itemstack.

* `/compost produce remove <item>`

  * Removes the selected produce entry for the currently loaded world from the config.

    * **item** : A string value of the item and optional NBT data.