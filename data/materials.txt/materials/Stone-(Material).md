##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Stone](./ui/menus/materials/Stone.png)

The `Stone` material is an outdoor surface with normal movement speed. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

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

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

Make your prison reception entrance look awesome with this material. Easily the nicest looking ground in the game.

##See Also

* [`MosaicFloor` (Material)](MosaicFloor \(Material\)) - the only surface that looks even remotely as nice IMHO
* [`Gravel` (Material)](Gravel \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))