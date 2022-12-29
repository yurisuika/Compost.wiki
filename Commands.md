Compost's commands are centered around its config. If you wish to purely edit the config via JSON, then only the first command will be useful to you. Otherwise, the rest allow for in-game configuration!

**Config**
`/compost config reload`
This will reload the config.
`/compost config reset`
This will set the config to its default values. Use with caution!

**Shuffle**
`/compost shuffle query`
This runs a query to check if automatic extraction shuffling is enabled or disabled.
`/config shuffle set <value>`
This sets the automatic extraction shuffling to _true_ or _false_.

**Groups**
`/compost groups query`
This runs a query on the number of entries in the config.
`/compost groups get`
This outputs a list of the entries in an sequential format.
`/compost groups reverse`
This reverses the order of all entries in the config.
`/compost groups shuffle`
This randomly shuffles around all entries in the config.

**Group**
`/compost group get <group>`
This outputs the selected entry.
`/compost group remove <group>`
This removes the selected entry from the config.
`/compost group add <item> <chance> <min> <max>`
This adds an entry to the end of the config.
`/compost group insert <group> <item> <chance> <min> <max>`
This inserts an entry at the selected position of the config.
`/compost group set <group> <item> <chance> <min> <max>`
This sets an entry at the selected position of the config.