##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Sand](./ui/menus/materials/Sand.png)

The `Sand` material is an outdoor terrain with very slow movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `Sand`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`MoveCost`](MoveCost) `0.50000`
* [`SoftEdged`](SoftEdged) `1`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`SpriteOverlayScale`](SpriteOverlayScale) `5`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 15` `y 10` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##Notes

Very slow movement and thus ideal for slowing down escaping prisoners.

##See Also

* [`Mud` (Material)](Sand \(Material\))
* [`Dirt` (Material)](Dirt \(Material\))