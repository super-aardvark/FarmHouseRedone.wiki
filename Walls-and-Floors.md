Defining walls and floors allows custom maps to change the shape of the farmhouse drastically while allowing new walls and floors to be changed with wallpaper and flooring items.

By making use of the **labels**, mappers can make complex room shapes, such as L-shaped hallways, which can be walled or floored as a single room.

While overlapping wall or floor definitions will not cause errors, it will result in odd behavior and should be avoided.

## Map Property Format
### `Walls` `x y label width height` [repeatable]
### `Floors` `x y label width height` [repeatable]

## Overview
Walls and floors are rectangles of tiles that a mapper wants to behave accordingly.  Defining something as a wall can allow wall-hanging furniture to be placed on them, as well as allow wallpaper to be used on it to change the wall's appearance.  Floors, similarly, will allow players to use a flooring item to change the appearance of the floor.

Be aware that using the `Walls` property will prevent the game from using the default walls entirely, and using `Floors` will do the same for floors.  If your goal is to add a wall or a floor to an otherwise unchanged farmhouse, be sure to add in those default walls and/or floors as well.

Walls and floors are both capable of spanning voids and gaps, but best practices to avoid unintended behavior would have you make separate walls and floors on each side of the gap.  When a wall or floor is changed using a wallpaper or floor item, only tiles found on the walls and floors tilesheet will be changed.  When wallpapering a wall, only wall tiles are changed, even if floor tiles are present, and vice-versa.

As a mapper, you can set the default wall or floor style simply by using that wall or floor in the map itself.  So long as the top-left corner of the wall or floor is a tile from the walls and floors tilesheet, the mod will apply the wall or floor of the **lowest layer** that is a wall or floor respectively.  If none is found, this will default to the standard wood panel walls or plank floor.  



## Example
![](https://i.gyazo.com/5c64d28bfa93324c681725fa8a74a437.png)

In this example, we have a wall we wish to define.  This wall is part of our hallway, so we will give it a label like `Hall`.  The green square marks the X and Y coordinate, (13, 5), for this wall.  The coordinate is always the top left corner.  To find the width, we simply count how many tiles wide the wall is.  Counting always starts with the coordinate tile, so a wall that is only one tile wide is given a width of 1, not 0.  We do the same for our height, and now we have our wall definition.

`Walls` `13 5 Hall 4 3`

Our hallway has a complex structure, and so we need to use multiple wall definitions.  The doorways on either side are supposed to match the wallpaper in our hallway.  To do that, we first need to get their coordinates, widths, and heights again.

![](https://i.gyazo.com/b0d1901ecbd97c897a659e33292e09b7.png)

Having done that, just by giving them the same label, these walls are now part of the same "room".  Any wallpaper applied to one of them will be applied to all of them.  Using these numbers, our property should now look like this:

`Walls` `13 5 Hall 4 3 11 6 Hall 2 3 17 6 Hall 2 3`

If this is too difficult to read, or you're having issues with things being out of order, you can use a "space equivalent" to help separate them.  To find a list of space equivalents, please visit the [Map Properties](https://github.com/mjSurber/FarmHouseRedone/wiki/Map-Properties) page.

`Walls` `(13 5 Hall 4 3, 11 6 Hall 2 3, 17 6 Hall 2 3)`

![](https://i.gyazo.com/b0d0760360b6b2b2fd477d4b74017c03.png)

This is the result.  Three separate walls, all acting as a single wall when using wallpaper.