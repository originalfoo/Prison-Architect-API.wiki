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

##Notes

The hairy uncle of `Grass`.

Doesn't appear on menu so not placeable in-game by player.

##See Also

* [`Grass` (Material)](LongGrass \(Material\))