##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![ConcreteWall](./ui/menus/materials/ConcreteWall.png)

The `ConcreteWall` material is the default wall material for `BuildingConcrete` foundations. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `ConcreteWall`
* [`ConstructionTime`](ConstructionTime) `5.00000`
* [`BlockMovement`](BlockMovement) `true`
* [`BlockVisibility`](BlockVisibility) `true`
* [`MoveCost`](MoveCost) `0.400000`
* [`SoftEdged`](SoftEdged) `-1`
* [`ObjectRequired`](ObjectRequired) `Brick`
* [`SpriteType`](SpriteType) `Linked`
* [`NumSprites`](NumSprites) `18`
* `BEGIN` [`Sprite0`](SpriteN) `x 1` `y 2` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 0` `y 2` `END`
* `BEGIN` [`Sprite2`](SpriteN) `x 1` `y 1` `END`
* `BEGIN` [`Sprite3`](SpriteN) `x 0` `y 1` `END`
* `BEGIN` [`Sprite4`](SpriteN) `x 1` `y 2` `END`
* `BEGIN` [`Sprite5`](SpriteN) `x 2` `y 1` `END`
* `BEGIN` [`Sprite6`](SpriteN) `x 2` `y 0` `END`
* `BEGIN` [`Sprite7`](SpriteN) `x 3` `y 0` `END`
* `BEGIN` [`Sprite8`](SpriteN) `x 3` `y 1` `END`
* `BEGIN` [`Sprite9`](SpriteN) `x 0` `y 0` `END`
* `BEGIN` [`Sprite10`](SpriteN) `x 1` `y 1` `END`
* `BEGIN` [`Sprite11`](SpriteN) `x 1` `y 0` `END`
* `BEGIN` [`Sprite12`](SpriteN) `x 1` `y 1` `END`
* `BEGIN` [`Sprite13`](SpriteN) `x 4` `y 2` `END`
* `BEGIN` [`Sprite14`](SpriteN) `x 4` `y 0` `END`
* `BEGIN` [`Sprite15`](SpriteN) `x 5` `y 2` `END`
* `BEGIN` [`Sprite16`](SpriteN) `x 4` `y 1` `END`
* `BEGIN` [`Sprite17`](SpriteN) `x 6` `y 2` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)) and [`.Walls`](obj.Walls).

##Notes

The difference between `ConcreteWall` and `BrickWall` is purely aesthetic.

A `ConcreteWall` is automatically constructed around completed `BuildingConcrete` foundations, except where they intersect with other foundations (in which case walls will be omitted or even removed).

##See Also

* [`Group`](Group) [`Wall`](Group)
* [`BuildingConcrete` (Material)](BuildingConcrete \(Material\))
* [`BrickWall` (Material)](BrickWall \(Material\))
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))
* [`BurntWall` (Material)](BurntWall \(Material\))
* [`Brick` (Consumable)](Brick \(Consumable\))