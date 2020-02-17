FarmHouse Redone allows modders to change the way the farm's patio is customized for each possible spouse, including custom NPC spouses.  The animation the spouse performs when using the patio can also be specified.

## Patio Maps

To create a custom patio layout, you must create a new map file named `Patio_<Spouse Name>.tbin` -- one for each spouse whose patio you want to customize.  For example, if you want to change the patio when the player marries Maru, you would create `Patio_Maru.tbin`.  Place these maps in the `/assets/maps/` directory.

## Patio Map Property Formats

You can set map properties on each patio map to controll the spouse's location and animation when using the patio.

### `Standing` `x y`

### `Animation` `frameId duration` [repeatable]

## Overview

### Standing

This property sets the coordinates on the patio map where the spouse will stand when using the patio.

### Animation

This property defines one or more frames of animation which the spouse will perform when using the patio.  `frameId` is the ID of the animation frame to use, and `duration` is how long that frame lasts, in millisecnds.

## Patio Location

The patio's location on the farm can also be customized.  See [[Exterior Relocations]].