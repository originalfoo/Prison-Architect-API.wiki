##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Foundations](./ui/toolbar/menus/materials/ConcreteFloor.png)

The `ConcreteFloor` material is an indoor floor covering with slightly faster than normal movement speed. 

##[materials.txt](materials.txt)

`BEGIN Material`

* [`Name`](Name) `ConcreteFloor`
* [`MoveCost`](ConstructionTime) `1.20000`
* [`SoftEdged`](SoftEdged) `1`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 20` `y 6` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##Notes

The default floor covering for all completed foundations.

##[Scripting](Object Scripting Guide)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)).

##See Also

* [`Building` (Material)](Building \(Material\))
* [`BuildingConcrete` (Material)](BuildingConcrete \(Material\))
* [`BuildingFrame` (Material)](BuildingFrame \(Material\))
* [`ConcreteTiles` (Material)](ConcreteTiles \(Material\))
* [`Brick` (Consumable)](Brick \(Consumable\))