##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Grass](./ui/menus/materials/Grass.png)

The `Grass` material is an outdoor terrain with slow movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `Grass`
* [`ConstructionTime`](ConstructionTime) `-1.00000` - removes it from the menu
* [`MoveCost`](MoveCost) `0.70000`
* [`SoftEdged`](SoftEdged) `1`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `GrassTurf`
* [`SpriteType`](SpriteType) `RandomArea`
* [`SpriteOverlayScale`](SpriteOverlayScale) `4`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 4` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 4` `y 2` `END`

`END`

##Notes

The well-groomed nephew of `LongGrass`.

##See Also

* [`LongGrass` (Material)](LongGrass \(Material\))