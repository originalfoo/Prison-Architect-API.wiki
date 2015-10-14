##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials)

The `BurntWall` material is is a special kind of wall that automatically replaces other types of wall when they have had prolonged exposure to `Fire`. 

##[materials.txt](materials.txt)

`BEGIN Material`

* [`Name`](Name) `BurntWall`
* [`ConstructionTime`](ConstructionTime) `-1.00000`
* [`BlockMovement`](BlockMovement) `true`
* [`BlockVisibility`](BlockVisibility) `true`
* [`MoveCost`](MoveCost) `0.400000`
* [`SoftEdged`](SoftEdged) `-1`
* [`ObjectRequired`](ObjectRequired) `Brick`
* [`SpriteType`](SpriteType) RandomArea  
* [`NumSprites`](NumSprites) 2
* `BEGIN` [`Sprite0`](SpriteN) `x 15` `y 6` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##Notes

`BurntWall` is not flammable.

The material is overlayed on top of existing walls to blacken them.

##[Scripting](Object Scripting Guide)

See [`Object.GetMaterial()`](Object.GetMaterial\(\))

##See Also

* [`BurntFloor` (Material)](BurntFloor \(Material\))
* `Fire` (Object)