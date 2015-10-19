##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![CeramicFloor](./ui/menus/materials/CeramicFloor.png)

The `CeramicFloor` material is an indoor floor covering with normal movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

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

##Notes

Often used in canteens, kitchens, and areas relating to prison labour. Anywhere that gets a lot of wear and tear and needs regular cleaning.

##See Also

* [Materials](Materials):
  * [`WhiteTiles`](WhiteTiles \(Material\))
* [Consumables](Consumables):
  * [`Brick`](Brick \(Consumable\))