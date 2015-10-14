##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Foundations](./ui/toolbar/menus/materials/ConcreteFloor.png)

The `ConcreteFloor` material is an indoor floor covering with slightly faster than normal movement speed. 

##[materials.txt](materials.txt)

`BEGIN Material`

* [`Name`](Name) `ConcreteFloor`
* [`MoveCost`](MoveCost) `1.20000`
* [`SoftEdged`](SoftEdged) `1`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 20` `y 6` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##Notes

The default floor covering for all completed building foundations.

Interestingly, despite being an indoor-only material, `ConcreteFloor` is automatically placed around any `PerimeterWall` that is built outdoors except for a few places where there are flower decals.


##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)).

##See Also

* [`Building` (Material)](Building \(Material\))
* [`BuildingConcrete` (Material)](BuildingConcrete \(Material\))
* [`BuildingFrame` (Material)](BuildingFrame \(Material\))
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))
* [`ConcreteTiles` (Material)](ConcreteTiles \(Material\))
* [`Brick` (Consumable)](Brick \(Consumable\))