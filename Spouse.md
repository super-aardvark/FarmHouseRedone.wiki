FarmHouseRedone gives mappers powerful control over the behavior of spouse rooms.  Not only does the mod allow you to move the spouse room, but the spouse room can be changed, altered, removed altogether, or even turned into several rooms.

## Map Property Format
### `Spouse` `x y [-flag(s)] [!name blacklist] [+name whitelist] [=name override]` [repeatable]

Just as with [walls and floors](https://github.com/mjSurber/FarmHouseRedone/wiki/Walls-and-Floors), you may define as many of these as you wish.  When the game detects that you are married, it will attempt to place **all** of the spouse rooms in this list, so long as the name blacklist and whitelist criteria are met.  Overlapping spouse rooms which are both allowed to spawn will often act unpredictably, so ensure that you either make overlapping spouse rooms mutually exclusive, or are using rooms which can overlap without issue.

The coordinates for placing the spouse room are the **top left tile** of the region, which is typically the top of a wall.  The image below shows the region of placement in yellow, and the tile to find the coordinates of in green.

![](https://i.gyazo.com/bfbaf73cb4a99086dff9ea3c640ea12d.png)

### Clearing Flags `-`
Clearing flags define aspects of the spouse room to ignore when placing.  Below is a list of these flags.

These flags always begin with `-`, as in `-wall`.  Like all other optional fields, these do not need to be grouped or in any order.

* `-wall` prevents the placement of the back wall of the spouse room, preserving what was there.
* `-floor` prevents the placement of the floor of the spouse room, preserving what was there.
* `-clutter` prevents the placement of the various furniture and knicknacks of the spouse room.
* `-window` prevents the placement of windows found in the spouse room.

### Name Blacklist `!`
The name blacklist is a list of spouse names, each prefixed with `!` as in `!Shane`, for whom this room will **not** spawn.  This can be used to ensure mutual-exclusivity, or as shorthand for when all but a few marriage candidates should make this room spawn.  You may use as many or as few of these as you wish, and are not required to use any blacklist at all.

As with all name flags in the `Spouse` property, these names do not have to be the name of a valid NPC.  While blacklisting a nonexistent NPC will not accomplish anything by default, it can be a way to add interaction with other mods which add that NPC.

### Name Whitelist `+`
The name whitelist is a list of spouse names, each prefixed with `+` as in `+Abigail`, for whom this room is allowed to spawn.  This can be used to have a specific spouse room location for a specific spouse or list of spouses.  For instance, defining a spouse room in the living room with `+Abigail`, and another one elsewhere with `!Abigail`, allows Abigial, and only Abigail, to move her belongings into the living room.  You may use as many or as few of these as you wish, and are not required to use any whitelist at all.

As with all name flags in the `Spouse` property, these names do not have to be the name of a valid NPC.  Whitelisting an NPC name who will never appear or be a marriage candidate is an easy way to remove the spouse room altogether.  By only having one spouse room, and never meeting its criteria, none will ever spawn.  You can also use this to add in functionality for other mods which add custom NPCs.

### Name Override `=`
The name override, declared with `=` as in `=Haley`, allows you even finer control over the spouse room by forcing it to place the spouse room it would have placed had you been married to an NPC of that name.  This does not change its bahvior regarding the whitelist and blacklist, only changing which room will spawn.  By using `=Haley`, it will not matter who you are married to; as long as you meet the requirements for the room, it will be Haley's room that spawns.

As with all name flags in the `Spouse` property, these names do not have to be the name of a valid NPC.  Using a name override for a nonexistent NPC can allow you to provide custom spouse rooms not tied to any particular spouse, which accent or alter the house in some way.  For instance, using `=Lounge`, you can have a lounge spawn in the house once the player gets married.  See below for how to create custom spouse rooms.

## Spouse Room Maps
FarmHouseRedone will always try to use a map called `[name]_spouseRoom` from within the `Maps` folder of the game if it is present, defaulting to the spouse room map from the vanilla game if that is not found, and then to aborting the placement if the NPC did not have a room on it (such as custom NPCs or custom marriage candidates).
Using Content Patcher, or manually patching the game files, can allow you to override the spouse rooms which will spawn for any given name.  Adding a map by the name `Penny_spouseRoom` to `Maps` will override the spouse room which will show up when placing Penny's spouse room.  By creating spouse room files for "names" such as "Lounge" or "Study", you can create general-purpose rooms which appear after getting married, by creating a spouse room definition along the lines of `x y =Lounge`

When making spouse rooms, it is important to note that the mod currently places exactly the map size of a vanilla spouse room, regardless of the size of your custom map.  Spouse rooms should be made to be exactly **6 tiles wide, 9 tiles tall**.

Keep in mind as well that spouse rooms can only use the three default tilesheets found in the FarmHouse map.  These are:
* townInterior.png
* farmhouse_tiles.png
* walls_and_floors.png

You may name the sheets anything you want to, but those must be the only tilesheets present.  You do not have to use all three of them, but cannot use any not in that list.  This is due to a limitation with changing the tilesheets in an actively loaded map.  You may, however, extend these sheets as needed.  Patching game files to expand the tilesheets to add new tiles is supported by this mod.

When using tiles from walls_and_floors, be aware that any wall or floor that extends over the top of them will treat them as it would any other tile from walls_and_floors.  This can allow the walls or floors of a spouse room to be changeable.