##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![MosaicFloor](./ui/menus/materials/MosaicFloor.png)

The `MosaicFloor` material is an indoor floor covering with fast movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `MosaicFloor`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`MoveCost`](MoveCost) `1.30000`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 10` `y 4` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##Notes

Often used in corridors due to it's fast speed and aesthetically pleasing design.

##See Also

* [`FancyTiles` (Material)](FancyTiles \(Material\))
* [`MarbleTiles` (Material)](MarbleTiles \(Material\))
* [`MetalFloor` (Material)](MetalFloor \(Material\)) - same speed
* [`Concrete` (Consumable)](Concrete \(Consumable\))