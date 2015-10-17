##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![FancyTiles](./ui/menus/materials/FancyTiles.png)

The `FancyTiles` material is an indoor floor covering with normal movement speed. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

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

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

Often used in chapel and visitation room.

##See Also

* [`MarbleTiles` (Material)](MarbleTiles \(Material\))
* [`MosaicFloor` (Material)](MosaicFloor \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))