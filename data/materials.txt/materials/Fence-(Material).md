##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Fence](./ui/menus/materials/Fence.png)

The `Fence` material is a lightweight wall structure for outdoor use. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `Fence`
* [`ConstructionTime`](ConstructionTime) `10.00000`
* [`BlockMovement`](BlockMovement) `true`
* [`MoveCost`](MoveCost) `0.400000`
* [`SoftEdged`](SoftEdged) `-1`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`Price`](Price) `-3`
* [`SpriteType`](SpriteType) `Connected`
* [`NumSprites`](NumSprites) `1`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 16` `END`

`END`

##Notes

The `Fence` is the only wall in the base game that doesn't block visibility. It can only be used outside.

##See Also

* [Settings](materials.txt):
  * [`Group`](Group) [`Wall`](Group) ?
* [Materials](Materials):
  * [`BrickWall`](BrickWall \(Material\))
  * [`BurntWall`](BurntWall \(Material\))
  * [`ConcreteWall`](ConcreteWall \(Material\))
  * [`PerimeterWall`](PerimeterWall \(Material\))