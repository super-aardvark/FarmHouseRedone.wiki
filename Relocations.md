FarmHouseRedone offers a few simply map properties to relocate specific parts of the FarmHouse map.  None of these change anything about the map itself, but do allow for behaviors to work properly.

## Map Property Formats
### `Entry` `x y`

### `Kitchen` `x y`

### `Bed` `x y`

### `Cellar` `x y`

## Overview
### Entry
The Entry property allows you to move the front door much more easily.  By changing this property, anyone entering the FarmHouse will appear at this tile.  This makes it unnecessary to change anything in the Farm map to change the door's position.

### Kitchen
The Kitchen property does not do very much, but tells your Spouse where to stand any time they are beginning their day, or pathing to, what the game believes is the kitchen.  This coordinate should be the spot you want the spouse to stand in when they will act as though they are in the kitchen.

### Bed
The Bed property allows you to move the bed while allowing the spouse to continue to path to it to sleep at night.  This tile should be the center of the double bed, or the right side of the single bed.

### Cellar
Not to be confused with [relocating the cellar stairs](https://github.com/mjSurber/FarmHouseRedone/wiki/Level-3-Upgrades), the Cellar property allows you to specify the tile on which you should appear when you have left the cellar and entered the FarmHouse.