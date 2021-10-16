## Usage

### Adding Kits

Command: `/kit add <kit_name> <cooldown_milliseconds>`\
Requires Permission: `kits.manage`

To add a kit, simply place the items you would like to be included in this kit
anywhere in your inventory and run the command `/kit add`.

### Claiming Kits

Command: `/kit claim <kit_name>`\
Requires Permission: `kits.claim.<kit_name>`

For players, claiming kits is simple. They simply type `/kit claim <kit_name>`.
If they have permissions to use the specified kit, and that kit is not on
cooldown for them, they receive the kit in their inventory (or on the ground if
their inventory is full.)

Brigadier suggestions are enabled, and will only suggest kits the player has
permissions for.

### Removing Kits

Command: `/kit remove <kit_name>`\
Requires Permission: `kits.manage`

To remove a kit, simply type `/kit remove <kit_name>`. This *irreversibly and
completely* **deletes** the specified kit from the server, for all users.


#### Reset a single kit for a player

Command: `/kit resetPlayerKit <player> <kit_name>`\
Requires Permission: `kits.manage`

#### Reset all kits for a player

Command: `/kit resetPlayer <player>`\
Requires Permission: `kits.manage`