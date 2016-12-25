# Commands:
|Command                       |Permission  |Description                                             |Arguments                                        |
|------------------------------|------------|--------------------------------------------------------|-------------------------------------------------|
|`/chestrandomizer`              |cr.access   |Allows you to see all command                           |admin, randomize, reload, metrics, updater       |
|`/chestrandomizer admin`        |cr.admin    |Admin commands|add, create, remove                      |                                                 |
|`/chestrandomizer admin add`    |cr.admin    |Adds the item in your main had to the specified group   |`/cr admin add <percent> [group]`                  |
|`/chestrandomizer admin create` |cr.admin    |Creates a group with the specified name|`/cr admin create <name>`|                                                 |
|`/chestrandomizer admin remove` |cr.admin    |Removes the specified group|`/cr admin remove [group]`    |                                                 |
|`/chestrandomizer randomize`    |cr.randomize|Places a chest at feet level with randomized contents   |`/cr r <group> <x> <y> <z> [facing] [world]`      |
|`/chestrandomizer reload`       |cr.reload   |Reloads chestrandomizer's config files|N/A              |                                                 |
|`/chestrandomizer updater`      |cr.updater  |Allows force-updating and opting in/out of updating     |opt-out, opt-in, update-now                      |
|`/chestrandomizer metrics`      |cr.metrics  |Allows opting in/out of metrics logging|opt-out, opt-in |                                                 |


# Permissions:
|Permission Node      |Default Value      |Description                       |
|---------------------|-------------------|----------------------------------|
|`cr.*`                 |op                 |Allows access to all the commands |
|`cr.access`            |op                 |Allows the use of `/cr`             | 
|`cr.randomize.*`         |op                 |Allows the use of all `/cr randomize` groups   |
|`cr.reload`            |op                 |Allows the use of `/cr reload`      |
