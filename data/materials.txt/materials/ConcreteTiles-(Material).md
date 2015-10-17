##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![ConcreteTiles](./ui/menus/materials/ConcreteTiles.png)

The `ConcreteTiles` material is an all-purpose floor covering with faster than normal movement speed.

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `ConcreteTiles`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`MoveCost`](MoveCost) `1.30000`
* [`SoftEdged`](SoftEdged) `-1`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 10` `y 6` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 2` `y 2` `END`

`END`

##Notes

Can be used both indoor and outdoor.

This material is sometimes left behind after using the `DemolishWalls` tool on exterior building walls.

##See Also

* [`DemolishWalls` (Material)](DemolishWalls \(Material\))
* [`ConcreteFloor` (Material)](ConcreteFloor \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))