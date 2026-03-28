The `/marker <player> <action>` command can be used to handle markers for admins or modpack devs. It is not used by normal players

### \<action\>

The action is what action should be done. Currently it only supports adding a Marker with `add`. This is **required**

## Add

The marker add command can be used to create Markers for players from the console or as an Operator

*`/marker <player> add <marker> <structure>`*

Full example: *`/marker JustDoom add [color=0.52,0.23,1.0,item=minecraft:diamond] minecraft:mineshaft`*

### \<player\>

This is the player to add the Marker to. This is **required**

### \<marker\>

The marker option is where all of the customisations come in. It works similar to specifying state for blocks or items in commands.

**Optional**. When not specified in the command it will create a default one.

Example: *`[pos=100,70,-52,color=0.25,1.0,0.0,icon=2]`*

#### Values

- type - The marker type. Mainly for modpack developers. It allows adding a type that can be targeted by the remove command. Example: *`custom_structure_location`*
- pos - The position of the Marker in the specified world or defaults to the running players world.
- color - An RGB colour value from 0.0 to 1.0.
- icon - The index for the built in icon it should use.
- item - The item that should be used for the icon instead of a built in one. Specified by its item id. Example: *`minecraft:dirt`*. Overrides the icon value
- dimension - The dimension the marker should appear in. Example *`minecraft:overworld`*
- canPlayerRemove - Whether the player can remove the marker. *`true|false`*
- canPlayerCustomise - Whether the player can customise the marker. *`true|false`*
- removeWhenNearby - The distance the player should be to remove the marker. Used by default for death markers. It is an int value. Setting to -1 will disable it

### \<structure\>

Allows you to specify the structure that the marker should appear at. Overrides the specified position in the marker values.

**Optional**. When not specified in the command it will default to the position specified in the marker

## Remove

This command can be used to remove specific markers from an online player

*`/marker <player> remove <marker_lite> <all|first>`*

### \<marker_lite\>

Marker lite allows specifying marker details to target, but it does not support every thing a marker has, like colour can not be targeted. It also has extra things that can be targeted like the dimension. It is required, but can be empty to target all markers with `[]`.

#### Values
- uuid - The uuid of this Marker, a unique value that will only ever target the one marker.
- type - The markers type to be specified. So all of a certain type can be targeted.
- position - The position of the Marker in the specified world, if no world is specified it searches all of them
- dimension - The world/dimension for it to search in/match for

### \<all|first\>

This is how to specify how many to target and remove. `first` just finds the first one and removes only that one. `all` removes every single match. Pretty obvious. It also defaults to `all` so be careful.

## Teleport

This command allows you to teleport to the specified marker from any online player.

*`/marker <player> teleport <marker_lite> <target_player>`*

The marker lite option behaves the same as the previous remove command. Except it will always only find the first marker to teleport to, and you can not teleport to all of them at once.

### \<target_player\>

This is the player you want to teleport to the marker. If not included it defaults to the player running the command. Only if this is specified can the command be run from the console.