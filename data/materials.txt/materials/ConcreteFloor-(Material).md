##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![ConcreteFloor](./ui/menus/materials/ConcreteFloor.png)

The `ConcreteFloor` material is an indoor floor covering with faster than normal movement speed. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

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

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

The default floor covering for all completed building foundations.

##See Also

* [`Building` (Material)](Building \(Material\))
* [`BuildingConcrete` (Material)](BuildingConcrete \(Material\))
* [`BuildingFrame` (Material)](BuildingFrame \(Material\))
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))
* [`ConcreteTiles` (Material)](ConcreteTiles \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))