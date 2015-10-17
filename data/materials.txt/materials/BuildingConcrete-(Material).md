##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials)

The `BuildingConcrete` material defines the foundations for `ConcreteWall` buildings.

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `BuildingConcrete`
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

The `BuildingConcrete` material is accessed from the "Building (Concrete)" option on the "Foundations" menu. It uses the same sprite as the `Building` material, the toolbar sprite must therefore be hard-coded.

A layer of `BuildingFrame` material will be constructed first, then the floor will be replaced with `ConcreteFloor` and the `ConcreteWall` will be added around the building (except where the building intersects with some existing building in which case some wall segments might be removed).

If enabled in the "Foundations" menu, `Light` objects will be placed at intervals throughout the building once fully constructed.

##See Also

* [Materials](Materials):
	 * [`Building`](Building \(Material\))
	 * [`BuildingFrame`](BuildingFrame \(Material\))
	 * [`ConcreteFloor`](ConcreteFloor \(Material\))
	 * [`ConcreteWall`](ConcreteWall \(Material\))
* [Objects](Objects):
  * `Light`