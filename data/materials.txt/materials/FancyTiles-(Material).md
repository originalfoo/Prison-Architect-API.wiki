##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Foundations](./ui/toolbar/menus/materials/FancyTiles.png)

The `FancyTiles` material is an indoor floor covering with normal movement speed. 

##[materials.txt](materials.txt)

`BEGIN Material`

* [`Name`](Name) `FancyTiles`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `AlignedArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 20` `y 8` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 2` `y 2` `END`

`END`

##Notes

Often used in chapel and visitor room.

##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)).

##See Also

* [`Building` (Material)](Building \(Material\))
* [`BuildingConcrete` (Material)](BuildingConcrete \(Material\))
* [`BuildingFrame` (Material)](BuildingFrame \(Material\))
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))
* [`ConcreteTiles` (Material)](ConcreteTiles \(Material\))
* [`Brick` (Consumable)](Brick \(Consumable\))