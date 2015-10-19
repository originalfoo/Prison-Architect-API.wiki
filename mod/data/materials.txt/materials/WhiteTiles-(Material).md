##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![WhiteTiles](./ui/menus/materials/WhiteTiles.png)

The `WhiteTiles` material is an indoor floor covering with normal movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `WhiteTiles`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* `BEGIN` [`Sprite0`](SpriteN) `x 22` `y 9` `END`

`END`

##Notes

Often used in infirmary, showers, toilets. Anywhere that needs mopping up regularly.

##See Also

* [`CeramicFloor` (Material)](CeramicFloor \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))