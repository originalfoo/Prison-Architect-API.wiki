##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Dirt](./ui/menus/materials/Dirt.png)

The `Dirt` material is an outdoor terrain with slow movement speed. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `Dirt`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`MoveCost`](MoveCost) `0.70000`
* [`SoftEdged`](SoftEdged) `1`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`SpriteType`](SpriteType) `RandomArea`
* [`SpriteOverlayScale`](SpriteOverlayScale) `5`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 5` `y 4` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

The illegitimate love-child of `Sand` and `Mud`.

##See Also

* [`Sand` (Material)](Sand \(Material\))
* [`Mud` (Material)](Mud \(Material\))