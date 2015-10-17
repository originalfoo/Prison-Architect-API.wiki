##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Stone](./ui/menus/materials/Stone.png)

The `Stone` material is an outdoor surface with normal movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `Stone`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `AlignedArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 25` `y 4` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##Notes

Make your prison reception entrance look awesome with this material. Easily the nicest looking ground in the game.

##See Also

* [`MosaicFloor` (Material)](MosaicFloor \(Material\)) - the only surface that looks even remotely as nice IMHO
* [`Gravel` (Material)](Gravel \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))