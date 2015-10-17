##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![MarbleTiles](./ui/menus/materials/MarbleTiles.png)

The `MarbleTiles` material is an indoor floor covering with normal movement speed. 

##Modding

The following modding options are available...

###`Material` Definition

The settings of this material can be [changed](Materials) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `MarbleTiles`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* `BEGIN` [`Sprite0`](SpriteN) `x 22` `y 8` `END`

`END`

###[`data/`](data)[`scripts/`](scripts)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)).

##Notes

Often used in toilets, showers and visitor rooms.

##See Also

* [`FancyTiles` (Material)](FancyTiles \(Material\))
* [`MosaicFloor` (Material)](MosaicFloor \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))