##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![CeramicFloor](./ui/menus/materials/CeramicFloor.png)

The `CeramicFloor` material is an indoor floor covering with normal movement speed. 

##Modding

The following modding options are available...

###`Material` Definition

The settings of this material can be [changed](Materials) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `CeramicFloor`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Brick`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 5` `y 6` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

###[`data/`](data)[`scripts/`](scripts)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)).

##Notes

Often used in canteens, kitchens, and areas relating to prison labour. Anywhere that gets a lot of wear and tear and needs regular cleaning.

##See Also

* [`WhiteTiles` (Material)](WhiteTiles \(Material\))
* [`Brick` (Consumable)](Brick \(Consumable\))