##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Foundations](./ui/toolbar/menus/materials/ConcreteFloor.png)

The `ConcreteTiles` material is an all-purpose floor covering with slightly faster than normal movement speed.

It can be used indoors and outdoors.

##[materials.txt](materials.txt)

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

Automatically placed around `PerimeterWall` and also placed when using `DemolishWalls` tool on building walls situated at the outside edge of foundations.

##[Scripting](Object Scripting Guide)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)).

##See Also

* [`DemolishWalls` (Material)](DemolishWalls \(Material\))
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))
* [`ConcreteFloor` (Material)](ConcreteFloor \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))