##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![LongGrass](./ui/menus/materials/LongGrass.png)

The `LongGrass` material is an outdoor terrain with slow movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `LongGrass`
* [`ConstructionTime`](ConstructionTime) `-1.00000` - removes it from the menu
* [`MoveCost`](MoveCost) `0.70000`
* [`SoftEdged`](SoftEdged) `1`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `GrassTurf`
* [`SpriteType`](SpriteType) `RandomArea`
* [`SpriteOverlayScale`](SpriteOverlayScale) `4`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 25` `y 6` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##Example Mods

* [Long Grass mod](http://steamcommunity.com/sharedfiles/filedetails/?id=536615313) - Adds long grass, which is locally sourced from nearby parks and can be used to give your incarceration facility that un-tended, wild look to match the quality of your inmates.

##Notes

The hairy uncle of `Grass`.

Doesn't appear on menu so not placeable in-game by player.

##See Also

* [`Grass` (Material)](LongGrass \(Material\))