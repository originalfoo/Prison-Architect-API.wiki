##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Foundations](./ui/toolbar/menus/materials/PerimeterWall.png)

The `PerimeterWall` material is a super-strong wall structure for outdoor use that makes it hard for prisoners to escape. 

##[materials.txt](materials.txt)

`BEGIN Material`

* [`Name`](Name) `PerimeterWall`
* [`ConstructionTime`](ConstructionTime) `25.00000`
* [`BlockMovement`](BlockMovement) `true`
* [`BlockVisibility`](BlockVisibility) `true`
* [`MoveCost`](MoveCost) `0.100000`
* [`SoftEdged`](SoftEdged) `-1`
* [`ObjectRequired`](ObjectRequired) `Brick`
* [`Price`](Price) `-150`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`SpriteType`](SpriteType) `Connected`
* [`NumSprites`](NumSprites) `1`
* `BEGIN` [`Sprite0`](SpriteN) `x 8` `y 16` `END`

`END`

##Notes

The `PerimeterWall` is much stronger than it's `BrickWall` and `ConcreteWall` counterparts. In addition, it greatly inhibits tunnelling due to it's very low `MoveCost` value.

When building `PerimeterWall`, the game will often automatically place `ConcreteFloor` material on tiles adjacent to the wall. Which is strange, considering that `ConcreteFloor` is an indoor-only floor covering.

##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)) and [`.Walls`](obj.Walls).

##See Also

* [`ConcreteFloor` (Material)](ConcreteFloor \(Material\))
* [`BrickWall` (Material)](BrickWall \(Material\))
* [`ConcreteWall` (Material)](ConcreteWall \(Material\))
* [`BurntWall` (Material)](BurntWall \(Material\))
* [`Brick` (Consumable)](Brick \(Consumable\))