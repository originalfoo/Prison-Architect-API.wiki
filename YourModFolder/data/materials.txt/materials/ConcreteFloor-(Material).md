##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![ConcreteFloor](./ui/menus/materials/ConcreteFloor.png)

The `ConcreteFloor` material is an indoor floor covering with faster than normal movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `ConcreteFloor`
* [`MoveCost`](MoveCost) `1.20000`
* [`SoftEdged`](SoftEdged) `1`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 20` `y 6` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##Notes

The default floor covering for all completed building foundations.

##See Also

* [`Building` (Material)](Building \(Material\))
* [`BuildingConcrete` (Material)](BuildingConcrete \(Material\))
* [`BuildingFrame` (Material)](BuildingFrame \(Material\))
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))
* [`ConcreteTiles` (Material)](ConcreteTiles \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))