Level 3 upgrades expand on the house upgrade that provides you with a Cellar.  Due to the way the cellar entrance was programmed, there **is no level 3 upgrade map**.  By making use of the `Level3` property, you can not only move the cellar entrance, but change its appearance, remove it entirely, or create a full suite of level 3 house upgrades.

## Map Property Format
### `Level3` `x y [-destructive] [name]` [repeatable]

## Overview
Much like [spouse rooms](https://github.com/mjSurber/FarmHouseRedone/wiki/Spouse), Level 3 upgrades are smaller maps which are pasted into the FarmHouse map.  The coordinates for each level 3 upgrade will be the **top left tile** for the region being pasted into.  When using the default cellar stairs, use this image guide below.  The tile coordinate is marked in green, and the region highlighted in yellow.

![](https://i.gyazo.com/bdefae1aa09a3ebfe35e2d2452cd38fa.png)

### `-destructive`
When using the `-destructive` flag, the pasted map will remove `Back` layer tiles when it is pasted if those tiles are left blank in the map section.  By default, empty tiles in the `Back` layer simply preserve the tiles on the FarmHouse map.  This can be used to alter the shape of the FarmHouse using Level 3 upgrades.

### `name`
By default, any definition in `Level3` will paste the **default cellar stairs**.  This allows for very simple moving of the cellar stairs, such as `Level3` `12 3`.

If you wish to create and use your own map sections, you may provide a name for the definition.  If a name is present, it will search the `Maps` folder in the game's content for a map by the name `[name]_levelthree`.  So a definition of `4 18 Attic` will have the mod attempt to find a map called `Attic_levelthree`, and paste it at `(4, 18)`.

## Level 3 Upgrade Maps
Unlike spouse rooms, Level 3 upgrade maps can be any size you want.  The mod will automatically find the size of the map, and paste the whole thing.  However, like spouse rooms, you may only use one of the three default tilesheets found in the FarmHouse map.  These are:
* townInterior.png
* farmhouse_tiles.png
* walls_and_floors.png

You may name the sheets anything you want to, but those must be the only tilesheets present. You do not have to use all three of them, but cannot use any not in that list. This is due to a limitation with changing the tilesheets in an actively loaded map. You may, however, extend these sheets as needed. Patching game files to expand the tilesheets to add new tiles is supported by this mod.

### Properties
Level 3 upgrade maps also **carry over map properties and tile properties**.  This allows you to add warps, walls, floors, actions, and anything else to the map through these upgrade maps.  In addition, the mod also slightly modifies the `Warp` property.

When creating warps in Level 3 upgrade maps, you have the option to create a "relative warp".  To create a relative warp, just use a tilde (`~`) to denote a coordinate as relative.  Any of the four coordinates can be made relative, even if the destination map is not the FarmHouse.  For example:

`Warp` `~1 ~3 Cellar 3 2`

`Warp` `1 3 Cellar ~3 ~2`

`Warp` `~1 3 Cellar ~3 2`

These are warps whose coordinates are changed by the position in which it was spawned.  When used on both the X and Y coordinate of the Warp's "from" coordinates, you can envision a relative warp as being a warp for a tile coordinate on the map section.  `~1 ~1` would place a warp one tile right, and one tile down, from the top left corner of the pasted section, regardless of where that section is.  Mathematically, a relative warp simply adds the X or Y coordinate of the top left corner of the map section to any relative X or Y coordinates.  So `~5 ~0` on a Level 3 Upgrade pasted at `25 4` would turn those relative coordinates into `30 4`.