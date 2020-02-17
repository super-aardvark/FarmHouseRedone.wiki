FarmHouseRedone makes use of the Map Properties found in all tIDE/Tiled maps to give map makers control over several features within the mod.  Below you will find a list of all current map properties used by the mod, and what formats are expected in them.  For a more in-depth explanation of how to use each property, please visit the page detailing the feature.

## How to Set Map Properties

Map properties are set in the map editor (typically Tiled or tIDE) when creating a map.  A mod like Content Patcher can also edit map properties on the fly, which could be useful if the map itself is also being edited in the same way.

## Coordinates

Unless otherwise noted, all coordinates (`x y`) are tile coordinates, where (0,0) is the tile in top-left corner of the map, with x increasing to the right and y increasing downward.

## Optional Fields
Optional fields are marked with `[]`.  Using one optional field does **not** require you to use all of the optional fields.  Optional fields may be written in any order, so long as they are within the portion of the property detailing them.  For example:

`Level3` `4 3 -destructive lounge`

is interpreted identically to

`Level3` `4 3 lounge -destructive`

but

`Level3` `4 lounge 3 -destructive`

will cause errors.

## Repeated Properties
When a property ends with `[repeatable]`, this means that you may define as many of these as you want within the property. This works the same way several properties within Stardew Valley work, such as the `Warp` property.

`Walls` `4 9 Hall 3 3` can be added to by simply adding a space and writing another definition, such as:

`Walls` `4 9 Hall 3 3 8 9 Hall 15 3`

## String Cleaning
To ease in the reading and writing of map properties, all properties handled by this mod are cleaned and stripped of several characters.  The following cleanup is done to each property before it is parsed:
* The characters `|_[](){},.` are replaced with spaces.
* Linebreaks are removed and replaced with spaces.
* Leading, trailing, and repeated spaces are removed.

This allows a property written like this:

`(25,12)`

to be read as

`25 12`

In other words, you can use the above listed characters to format the property however you like.  The examples on this page showcase some possibilities.

***
# Farmhouse Properties
These properties can be set on the Farmhouse interior map to control its content and behavior.

### [`Walls`](Walls-and-Floors) `x y label width height` [repeatable]
Working examples:

`Walls` `15 3 Kitchen 9 3`

`Walls` `15 3 Kitchen 9 3 1 3 Living 4 3 10 1 Kitchen 5 3`

`Walls` `(15,3) Kitchen {9,3} | (1,3) Living {4,3} | (10,1) Kitchen {5,3}`

### [`Floors`](Walls-and-Floors) `x y label width height` [repeatable]
Working examples:

`Floors` `1 6 Dining 9 27`

`Floors` `1 6 Dining 9 27, 11 1 Hall 4 3, 11 6 Dining 5 3`

### [`Entry`](Interior-Relocations) `x y`
Working example:

`Entry` `1 6`

### [`Kitchen`](Interior-Relocations) `x y`
Working example:

`Kitchen` `14 8`

### [`Bed`](Interior-Relocations) `x y`
Working example:

`Bed` `8 3`

### [`Cellar`](Interior-Relocations) `x y`
Working example:

`Cellar` `6 10`

### [`Level3`](Level-3-Upgrades) `x y [-destructive] [name]` [repeatable]
Working examples:

`Level3` `9 15`

`Level3` `9 15 | 12 26 attic | 3 10 lounge -destructive`

### [`Spouse`](Spouse) `x y [-flag(s)] [!name blacklist] [+name whitelist] [=name override]` [repeatable]
Controls the Spouse Rooms(s).  This property is much more complex than most others, with several optional fields.  Please visit the [Spouse](Spouse) page for a more detailed explanation of the feature.

Working examples:

`Spouse` `4 11`

`Spouse` `4 11 -clutter -windows -floor`

`Spouse` `4 11 =Shane, 28 19, 5 24 -floor =Study`

`Spouse` `4 11 -clutter -floor -wall -windows !Shane !Haley !Wizard =Abigail`

***
# Farm Properties
These properties can be set on the Farm exterior map to control the locations of various things.

### [`FarmHouse`](Exterior-Relocations) `x y [#weight]` [repeatable]`

Working examples:

`FarmHouse` `64 14`  (Default)

`FarmHouse` `(60 14) #50, (62 14), (64 14), (66 14) #50`


### [`GreenHouse`](Exterior-Relocations) `x y`

Working examples:

`GreenHouse` `25 6`  (Default)


### [`Mailbox`](Exterior-Relocations) `x y`

Working examples:

`Mailbox` `68 16`  (Default)


### [`Patio`](Exterior-Relocations) `x y`

Working examples:

`Patio` `69 6`  (Default)


### [`ShippingBin`](Exterior-Relocations) `x y`

Working examples:

`ShippingBin` `71 14`  (Default)

### [`Shrine`](Exterior-Relocations) `x y`

Working examples:

`Shrine` `8 7`  (Default)


### [`WarpStatue`](Exterior-Relocations) `x y`

Working examples:

`WarpStatue` `48 7`  (Default)


***
# Patio Properties
These properties can be set on a [patio map](Patio) to control the behavior of the spouse on the patio.

### [`Standing`](Patio) `x y`
Where on the patio the player's spouse will appear when using the patio.

Working examples:

`Standing` `2 4`  (Default)

### [`Animation`](Patio) `frameId duration` [repeatable]
Animation frames for the spouse to do while on the patio.

Working examples:

`Animation` `18 6000 19 500` (Default Penny)

`Animation` `16 500, 17 500, 18 500, 19 500` (Default Abigail)

