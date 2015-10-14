##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Foundations](./ui/toolbar/menus/materials/WhiteTiles.png)

The `WhiteTiles` material is an indoor floor covering with normal movement speed. 

##[materials.txt](materials.txt)

`BEGIN Material`

* [`Name`](Name) `WhiteTiles`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* `BEGIN` [`Sprite0`](SpriteN) `x 22` `y 9` `END`

`END`

##Notes

Often used in infirmary, showers, toilets.

##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)).

##See Also

* [`CeramicFloor` (Material)](CeramicFloor \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))