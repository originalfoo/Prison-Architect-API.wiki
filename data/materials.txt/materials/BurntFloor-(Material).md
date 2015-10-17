##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials)

The `BurntFloor` material is is a special kind of wall that automatically appears on areas of ground or floor that have suffered prolonged exposure to `Fire`. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `BurntFloor`
* [`ConstructionTime`](ConstructionTime) `-1.00000`
* [`MoveCost`](MoveCost) `0.500000`
* [`SoftEdged`](SoftEdged) `1`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`  
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 20` `y 4` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

See [`Object.GetMaterial()`](Object.GetMaterial\(\))

##Notes

`BurntFloor` is not flammable.

The material is overlaid on top of existing ground or floor tiles to blacken them.

The `ObjectRequired` causes deliveries of `Concrete` to be made, possibly to ensure that stocks are available for subsequent rebuilding of walls.

##See Also

* [`BurntFloor` (Material)](BurntFloor \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))
* `Fire` (Object)