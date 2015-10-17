##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Fence](./ui/menus/materials/Fence.png)

The `Fence` material is a lightweight wall structure for outdoor use. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `Fence`
* [`ConstructionTime`](ConstructionTime) `10.00000`
* [`BlockMovement`](BlockMovement) `true`
* [`MoveCost`](MoveCost) `0.400000`
* [`SoftEdged`](SoftEdged) `-1`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`Price`](Price) `-3`
* [`SpriteType`](SpriteType) `Connected`
* [`NumSprites`](NumSprites) `1`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 16` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)) and [`.Walls`](obj.Walls).

##Notes

The `Fence` is the only wall in the base game that doesn't block visibility. It can only be used outside.

##See Also

* [`Group`](Group) [`Wall`](Group) ?
* [`BrickWall` (Material)](BrickWall \(Material\))
* [`BurntWall` (Material)](BurntWall \(Material\))
* [`ConcreteWall` (Material)](ConcreteWall \(Material\))
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))