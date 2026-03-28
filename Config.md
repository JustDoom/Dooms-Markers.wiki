There is a nice little config for stuff :)

Default config
```
{
  "max_markers": 50,
  "death_markers": {
    "enabled": true,
    "remove_when_nearby_distance": 5
  },
  "allowed_dimensions": {
    "whitelist": false,
    "dimensions": [
      "minecraft:the_nether"
    ]
  }
}
```

## max_markers

This option is how many markers the player is limited to. This can not be disabled currently, so just set to a really large number if you want.

## death_markers

This is a section that allows configuring anything death marker related

### enabled

I will let you figure this one out ;)

### remove_when_nearby_distance

How close should the player be able to get before the marker auto deletes itself. Set to -1 to disable

## allowed_dimensions

Options for configuring whitelisted/blacklisted worlds for the markers

### whitelist

A true/false option for if the following list should act in a whitelist or blacklist mode. If set to true it will act as a whitelist

### dimensions

The list of dimensions to be whitelisted/blacklisted.

If `whitelist` is set to true and this is the list.

```
    "dimensions": [
      "minecraft:the_nether"
    ]
```
Then markers can only be created in the listed worlds, which here is the Nether. If it is set to blacklist, then players can not create any markers in the nether but can in the overworld and the end.

Death markers and markers from maps do not follow this rule currently. But they are not allowed to be customised to prevent possible abuse for now. I want to improve the config system in the future to allow better configuration of all this.
