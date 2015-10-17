##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![PerimeterWall](./ui/menus/materials/PerimeterWall.png)

The `PerimeterWall` material is a super-strong wall structure for outdoor use that makes it hard for prisoners to escape. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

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

###Scripting

See [Materials - Scripting](Materials#scripting)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)) and [`.Walls`](obj.Walls).

##Notes

The `PerimeterWall` is much stronger than it's `BrickWall` and `ConcreteWall` counterparts. In addition, it greatly inhibits tunnelling due to it's very low `MoveCost` value.

When building `PerimeterWall`, the game will often automatically place `PavingStone` material on tiles adjacent to the wall.

##See Also

* [`Group`](Group) [`Wall`](Group)
* [`BrickWall` (Material)](BrickWall \(Material\))
* [`BurntWall` (Material)](BurntWall \(Material\))
* [`ConcreteWall` (Material)](ConcreteWall \(Material\))
* [`PavingStone` (Material)](PavingStone \(Material\))
* [`Brick` (Consumable)](Brick \(Consumable\))