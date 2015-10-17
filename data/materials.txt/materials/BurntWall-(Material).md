##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials)

The `BurntWall` material is is a special kind of wall that is automatically overlaid on walls that have suffered prolonged exposure to `Fire`. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `BurntWall`
* [`ConstructionTime`](ConstructionTime) `-1.00000`
* [`BlockMovement`](BlockMovement) `true`
* [`BlockVisibility`](BlockVisibility) `true`
* [`MoveCost`](MoveCost) `0.400000`
* [`SoftEdged`](SoftEdged) `-1`
* [`ObjectRequired`](ObjectRequired) `Brick`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 15` `y 6` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)) and [`.Walls`](obj.Walls).

##Notes

`BurntWall` is not flammable.

The material is overlaid on top of existing walls to blacken them.

The `ObjectRequired` causes deliveries of `Brick` to be made, possibly to ensure that stocks are available for subsequent rebuilding of walls.

##See Also

* [`Group`](Group) [`Wall`](Group) ?
* [`BurntFloor` (Material)](BurntFloor \(Material\))
* [`Brick` (Consumable)](Brick \(Consumable\))
* `Fire` (Object)