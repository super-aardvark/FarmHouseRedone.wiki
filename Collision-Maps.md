FarmHouseRedone can replace the Farmhouse and Greenhouse exteriors on the Farm map.  

## Farmhouse
The greenhouse exterior can be replaced by providing a map file, `Collision_FarmHouse.tbin`.  A couple of special properties can be set on this map.

### `Porch` `x y`
This map property sets the location where the player's spouse will stand when spending time on the porch.

### `Chimney` `[x] [y]`
This is a **tile** property, set on one or more tiles in the `Buildings` layer.  The coordinates are **pixel** coordinates relative to the tile.  If no coordinates are given, the center of the tile will be used.  This is where smoke comes out.


## Greenhouse

The greenhouse exterior can be replaced by providing a map file, `Collision_GreenHouse.tbin`.