##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Foundations](./ui/toolbar/menus/materials/Fence.png)

The `Fence` material is a lightweight wall structure for outdoor use. 

##[materials.txt](materials.txt)

`BEGIN Material`

* [`Name`](Name) `PerimeterWall`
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

##Notes

The `Fence` is the only wall in the base game that doesn't block visibility. It can only be used outside.

##[Scripting](Object Scripting Guide)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)) and [`.Walls`](obj.Walls).

##See Also

* [`BrickWall` (Material)](BrickWall \(Material\))
* [`BurntWall` (Material)](BurntWall \(Material\))
* [`ConcreteWall` (Material)](ConcreteWall \(Material\))
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))
* [`Brick` (Consumable)](Brick \(Consumable\))