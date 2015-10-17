##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![PerimeterWall](./ui/menus/materials/PerimeterWall.png)

The `PerimeterWall` material is a super-strong wall structure for outdoor use that makes it hard for prisoners to escape. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `PerimeterWall`
* [`ConstructionTime`](ConstructionTime) `25.00000`
* [`BlockMovement`](BlockMovement) `true`
* [`BlockVisibility`](BlockVisibility) `true`
* [`MoveCost`](MoveCost) `0.100000`
* [`SoftEdged`](SoftEdged) `-1`
* [`ObjectRequired`](ObjectRequired) `Brick`
* [`Price`](Price) `-150`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`SpriteType`](SpriteType) `Connected`
* [`NumSprites`](NumSprites) `1`
* `BEGIN` [`Sprite0`](SpriteN) `x 8` `y 16` `END`

`END`

##Notes

The `PerimeterWall` is much stronger than it's `BrickWall` and `ConcreteWall` counterparts. In addition, it greatly inhibits tunnelling due to it's very low `MoveCost` value.

When building `PerimeterWall`, the game will often automatically place `PavingStone` material on tiles adjacent to the wall.

##See Also

* [Settings](materials.txt):
  * [`Group`](Group) [`Wall`](Group)
* [Materials](Materials):
  * [`BrickWall`](BrickWall \(Material\))
  * [`BurntWall`](BurntWall \(Material\))
  * [`ConcreteWall`](ConcreteWall \(Material\))
  * [`Fence`](Fence \(Material\))
  * [`PavingStone`](PavingStone \(Material\))
* [Consumables](Consumables):
  * [`Brick`](Brick \(Consumable\))