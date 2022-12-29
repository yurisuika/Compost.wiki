Compost's commands are centered around its config. If you wish to purely edit the config via JSON, then only the first command will be useful to you. Otherwise, the rest allow for in-game configuration!

In all instances below, the following rules apply:

**value** : A boolean value (true/false).

**group** : An integer value of the group's position in the config. This starts from 1.

**item** : A string value of the item and optional NBT data.

**chance** : A double value of the chance to generate the item.

**min** : An integer value of the minimum count of the item.

**max** : An integer value of the maximum count of the item.

***

**Config**

* `/compost config reload`

  * Reloads the config.

* `/compost config reset`

  * Resets the config to its default values. Use with caution!

***

**Shuffle**

* `/compost shuffle query`

  * Queries whether automatic extraction shuffling is enabled or disabled.

* `/config shuffle set <value>`

  * Sets the automatic extraction shuffling to _true_ or _false_.

***

**Groups**

* `/compost groups query`

  * Queries the number of entries in the config.

* `/compost groups get`

  * Gets a list of the entries in an sequential format.

* `/compost groups reverse`

  * Reverses the order of all entries in the config.

* `/compost groups shuffle`

  * Shuffles around all entries in the config.

***

**Group**

* `/compost group get <group>`

  * Gets the selected entry.

* `/compost group remove <group>`

  * Removes the selected entry from the config.

* `/compost group add <item> <chance> <min> <max>`

  * Adds an entry to the end of the config.

* `/compost group insert <group> <item> <chance> <min> <max>`

  * Inserts an entry at the selected position of the config.

* `/compost group set <group> <item> <chance> <min> <max>`

  * Sets an entry at the selected position of the config.