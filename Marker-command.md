The marker command can be used to create Markers for players from the console or as an Operator

*`/marker <player> <action> <marker> <structure>`*

Full example: *`/marker JustDoom add [color=0.52,0.23,1.0,item=minecraft:diamond] minecraft:mineshaft`*

### \<player\>

This is the player to add the Marker to. This is **required**

### \<action\>

The action is what action should be done. Currently it only supports adding a Marker with `add`. This is **required**

### \<marker\>

The marker option is where all of the customisations come in. It works similar to specifying state for blocks or items in commands.

**Optional**. When not specified in the command it will create a default one.

Example: *`[pos=100,70,-52,color=0.25,1.0,0.0,icon=2]`*

#### Values

- pos - The position of the Marker in the specified world or defaults to the running players world.
- color - An RGB colour value from 0.0 to 1.0.
- icon - The index for the built in icon it should use.
- item - The item that should be used for the icon instead of a built in one. Specified by its item id. Example: *`minecraft:dirt`*. Overrides the icon value
- dimension - The dimension the marker should appear in. Example *`minecraft:overworld`*

### \<structure\>

Allows you to specify the structure that the marker should appear at. Overrides the specified position in the marker values.

**Optional**. When not specified in the command it will default to the position specified in the marker