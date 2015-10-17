##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![BrickWall](./ui/menus/materials/BrickWall.png)

The `BrickWall` material is the default wall material for `Building` foundations. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `BrickWall`
* [`ConstructionTime`](ConstructionTime) `5.00000`
* [`BlockMovement`](BlockMovement) `true`
* [`BlockVisibility`](BlockVisibility) `true`
* [`MoveCost`](MoveCost) `0.400000`
* [`SoftEdged`](SoftEdged) `-1`
* [`ObjectRequired`](ObjectRequired) `Brick`
* [`SpriteType`](SpriteType) `Connected`
* [`NumSprites`](NumSprites) `1`
* `BEGIN` [`Sprite0`](SpriteN) `x 8` `y 8` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)) and [`.Walls`](obj.Walls).

##Notes

The difference between `BrickWall` and `ConcreteWall` is purely aesthetic.

A `BrickWall` is automatically constructed around completed `Building` foundations, except where they intersect with other foundations (in which case walls will be omitted or even removed).

##See Also

* [`Group`](Group) [`Wall`](Group)
* [`Building` (Material)](Building \(Material\))
* [`ConcreteWall` (Material)](ConcreteWall \(Material\))
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))
* [`BurntWall` (Material)](BurntWall \(Material\))
* [`Brick` (Consumable)](Brick \(Consumable\))