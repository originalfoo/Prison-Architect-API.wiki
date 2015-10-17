##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Dirt](./ui/menus/materials/Dirt.png)

The `Dirt` material is an outdoor terrain with slow movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `Dirt`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`MoveCost`](MoveCost) `0.70000`
* [`SoftEdged`](SoftEdged) `1`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`SpriteType`](SpriteType) `RandomArea`
* [`SpriteOverlayScale`](SpriteOverlayScale) `5`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 5` `y 4` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##Notes

The illegitimate love-child of `Sand` and `Mud`.

##See Also

* [`Sand` (Material)](Sand \(Material\))
* [`Mud` (Material)](Mud \(Material\))