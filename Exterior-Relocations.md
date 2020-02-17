FarmHouseRedone offers a few simple map properties to relocate specific parts of the Farm map.  None of these change anything about the map itself, but do allow for behaviors to work properly.  Note that these properties must be set on the Farm map (exterior), not the Farmhouse map (interior).

## Map Property Formats

### `FarmHouse` `x y [#weight]` [repeatable]

### `GreenHouse` `x y`

### `Mailbox` `x y`

### `Patio` `x y`

### `ShippingBin` `x y`

### `Shrine` `x y`

### `WarpStatue` `x y`

## Overview

### FarmHouse
The FarmHouse property allows you to set the location of the farmhouse on the farm.  Provide the tile coordinates of the front door of the farmhouse.  You can provide more than one pair of coordinates, in order to randomize the location of the farmhouse on each playthrough.  You can also assign each location a weight that determines how likely the location is to be chosen.  The default weight is 100, so if you provide a property of `FarmHouse 70 14 #50 55 27`, then there will be a 33% chance (50/150) of the farmhouse front door being placed at (70,14) and a 66% chance (100/150) of it being placed at (55,27).

### GreenHouse
The GreenHouse property sets the coordinates of the northwest corner of the greenhouse.

### Patio
The Patio property allows you to move the farm's patio, which is a small area that changes according to the farmer's spouse.  The coordinates are for the northwest corner of the area that will be changed/replaced when the player marries.  For changing the contents of the patio, see the [[Patio]] page.

### Mailbox
The Mailbox property sets the location of the mailbox.

### ShippingBin
The ShippingBin property allows you to move the shipping bin to a new location.  The coordinates are for the left side of the bin.

### Shrine
The Shrine property sets the location of Grandpa's Shrine.

### WarpStatue
The WarpStatue property sets the location of the farm's warp statue.  The player will appear just below this tile when warping to the farm by magical means.
