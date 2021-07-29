## Advanced

**Kits** stores most of its data in `nbt` files, using Minecraft's NBT format.
You can modify and create such files with a tool like [NBTExplorer](nbtexp).

### Kit Config Files

If, for whatever reason, you wish to configure kits manually, instead of using
the built-in commands, you can do so by modifying the kit files directly.

Kit files are stored in the directory `config/kits` in Minecraft's NBT format.

This allows you to modify kit contents or cooldowns after creation, or even add
entirely new kits.

### Player Kit Usage Files

Whenever a player successfully claims a kit, the time at which this kit was
claimed is recorded in a user-specific file named `<player_uuid>.nbt` in the directory
`world/kits_user_data`.

If you wish to reset or modify when a user can next use a kit that they have
already claimed, you can edit the time specified in this file (stored as
[milliseconds since Epoch](https://www.epochconverter.com/)). To reset all kit
cooldowns for a given user, simply delete the nbt file that corresponds to them.
