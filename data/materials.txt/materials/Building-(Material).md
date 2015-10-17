##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials)

The `Building` material is found on the "Foundations" menu and defines the foundations for `BrickWall` buildings.

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `Building`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`BlockMovement`](BlockMovement) `true`
* [`MoveCost`](MoveCost) `0.800000`
* [`SoftEdged`](SoftEdged) `-1`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* `BEGIN` [`Sprite0`](SpriteN) `x 6` `y 14` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

The `Building` material is accessed from the "Building (Brick)" option on the "Foundations" menu. It uses the same sprite as the `BuildingConcrete` material, the toolbar sprite must therefore be hardcoded.

A layer of `BuildingFrame` material will be constructed first, then the floor will be replaced with `ConcreteFloor` and the `BrickWall` will be added around the building (except where the building intersects with some existing building in which case some wall segments might be removed).

If enabled in the "Foundations" menu, `Light` objects will be placed at intervals throughout the building once fully constructed.

##See Also

* [Materials](Materials):
  * [`BuildingConcrete`](BuildingConcrete \(Material\))
  * [`BuildingFrame`](BuildingFrame \(Material\))
  * [`ConcreteFloor`](ConcreteFloor \(Material\))
  * [`BrickWall`](BrickWall \(Material\))
* [Objects](Objects):
  * `Light`