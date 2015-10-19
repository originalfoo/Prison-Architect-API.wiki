##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![MetalFloor](./ui/menus/materials/MetalFloor.png)

The `MetalFloor` material is an indoor floor covering with fast movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `MetalFloor`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`MoveCost`](MoveCost) `1.30000`
* [`SoftEdged`](SoftEdged) `-1`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 15` `y 8` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##Notes

Perhaps the strangest floor in the game, it's notable for its higher than usual movement speed.

It's sometimes used in `Security` rooms and around `WaterPumpStation` installations, wherever easy access to under-floor pipes and cables are required. Looks great in the `Armoury`.

##See Also

* [`ConcreteTiles` (Material)](ConcreteTiles \(Material\))
* [`MosaicFloor` (Material)](MosaicFloor \(Material\)) - same speed
* [`Concrete` (Consumable)](Concrete \(Consumable\))