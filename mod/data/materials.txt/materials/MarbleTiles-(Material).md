##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![MarbleTiles](./ui/menus/materials/MarbleTiles.png)

The `MarbleTiles` material is an indoor floor covering with normal movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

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

##See Also

* [`FancyTiles` (Material)](FancyTiles \(Material\))
* [`MosaicFloor` (Material)](MosaicFloor \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))