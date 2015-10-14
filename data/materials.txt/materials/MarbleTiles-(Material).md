##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Foundations](./ui/toolbar/menus/materials/MarbleTiles.png)

The `MarbleTiles` material is an indoor floor covering with normal movement speed. 

##[materials.txt](materials.txt)

`BEGIN Material`

* [`Name`](Name) `MarbleTiles`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* `BEGIN` [`Sprite0`](SpriteN) `x 22` `y 8` `END`

`END`

##Notes

Often used in toilets, showers and visitor rooms.

##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)).

##See Also

* [`Building` (Material)](Building \(Material\))
* [`BuildingConcrete` (Material)](BuildingConcrete \(Material\))
* [`BuildingFrame` (Material)](BuildingFrame \(Material\))
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))
* [`ConcreteTiles` (Material)](ConcreteTiles \(Material\))
* [`Brick` (Consumable)](Brick \(Consumable\))