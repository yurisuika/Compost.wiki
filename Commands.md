Compost's commands are centered around its config. If you wish to purely edit the config via JSON, then only the first command will be useful to you. Otherwise, the rest allow for in-game configuration!

***

**Config**

* `/compost config reload`

  * Reloads the config.

* `/compost config reset`

  * Resets the config to its default values. Use with caution!

***

**Groups**

* `/compost groups query`

  * Queries a list of the entries in an sequential format.

* `/compost groups add <item> <chance> <min> <max>`

  * Adds an entry to the end of the config.

    * **item** : A string value of the item and optional NBT data.

    * **chance** : A double value of the chance to generate the item.

    * **min** : An integer value of the minimum count of the itemstack.

    * **max** : An integer value of the maximum count of the itemstack.

* `/compost groups remove <group>`

  * Removes the selected entry from the config.

    * **group** : An integer value of the group's position in the config. This starts from 1.