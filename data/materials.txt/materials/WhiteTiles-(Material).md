##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![WhiteTiles](./ui/menus/materials/WhiteTiles.png)

The `WhiteTiles` material is an indoor floor covering with normal movement speed. 

##Modding

The following modding options are available...

###`Material` Definition

The settings of this material can be [changed](Materials) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `WhiteTiles`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* `BEGIN` [`Sprite0`](SpriteN) `x 22` `y 9` `END`

`END`

###[`data/`](data)[`scripts/`](scripts)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)).

##Notes

Often used in infirmary, showers, toilets. Anywhere that needs mopping up regularly.

##See Also

* [`CeramicFloor` (Material)](CeramicFloor \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))