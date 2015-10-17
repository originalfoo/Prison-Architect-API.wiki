##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![BrickWall](./ui/menus/materials/BrickWall.png)

The `BrickWall` material is the default wall material for `Building` foundations. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `BrickWall`
* [`ConstructionTime`](ConstructionTime) `5.00000`
* [`BlockMovement`](BlockMovement) `true`
* [`BlockVisibility`](BlockVisibility) `true`
* [`MoveCost`](MoveCost) `0.400000`
* [`SoftEdged`](SoftEdged) `-1`
* [`ObjectRequired`](ObjectRequired) `Brick`
* [`SpriteType`](SpriteType) `Connected`
* [`NumSprites`](NumSprites) `1`
* `BEGIN` [`Sprite0`](SpriteN) `x 8` `y 8` `END`

`END`

##Notes

The difference between `BrickWall` and `ConcreteWall` is purely aesthetic.

A `BrickWall` is automatically constructed around completed `Building` foundations, except where they intersect with other foundations (in which case walls will be omitted or even removed).

##See Also

* [Settings](materials.txt):
  * [`Group`](Group) [`Wall`](Group) ?
* [Materials](Materials):
  * [`Building`](Building \(Material\))
  * [`ConcreteWall`](ConcreteWall \(Material\))
  * [`PerimeterWall`](PerimeterWall \(Material\))
  * [`BurntWall`](BurntWall \(Material\))
* [Consumables](Consumables):
  * [`Brick`](Brick \(Consumable\))