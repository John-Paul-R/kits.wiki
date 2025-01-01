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

#### Claiming kits through the GUI

To open the GUI, run `/kits`. Each item in the opened inventory corresponds to
a kit. Click to claim!

Brigadier suggestions are enabled, and will only suggest kits the player has
permissions for.

### Set Kit Display Item

Command: `/kit setDisplayItem <kit_name> <item_identifier>`\
Requires Permission: `kits.manage`

To change how a kit is displayed in the GUI, run `/kit setDisplayItem <kit_name> <item_identifier>`.
This will make the item render as the specified item when it is available to be claimed.

### Removing Kits

Command: `/kit remove <kit_name>`\
Requires Permission: `kits.manage`

To remove a kit, simply type `/kit remove <kit_name>`. This *irreversibly and
completely* **deletes** the specified kit from the server, for all users.

### Reset kit cooldowns

#### Reset a single kit for a player

Command: `/kit resetPlayerKit <player> <kit_name>`\
Requires Permission: `kits.manage`

#### Reset all kits for a player

Command: `/kit resetPlayer <player>`\
Requires Permission: `kits.manage`

### Starter Kit

To grant a kit only when players first join the server, you can set the kit as the starter kit.

To do so, specify the kit's name as the `starter_kit` in the kits config file (`config/kits.properties`)
e.g.

```properties
#Kits Config
#Config Documentation: https://github.com/John-Paul-R/kits/wiki/Basic-Usage
#Sat Jan 15 10:28:49 EST 2022
starter_kit=myKitName
```

Additionally, you can choose whether receiving this starter kit on join will trigger the cooldown for that kit or not via the `starter_kit_set_cooldown` config option.

## Additional Customization via Config (`config/kits.properties`) 

### `/kits` menu title

By default, `/kits` opens a menu with the title `"Claim Kit"`. You can change this by modifying the value of the `kits_menu_title` property to something else.