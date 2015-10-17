##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Grass](./ui/menus/materials/Grass.png)

The `Grass` material is an outdoor terrain with slow movement speed. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `Grass`
* [`ConstructionTime`](ConstructionTime) `-1.00000` - removes it from the menu
* [`MoveCost`](MoveCost) `0.70000`
* [`SoftEdged`](SoftEdged) `1`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `GrassTurf`
* [`SpriteType`](SpriteType) `RandomArea`
* [`SpriteOverlayScale`](SpriteOverlayScale) `4`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 4` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 4` `y 2` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

The well-groomed nephew of `LongGrass`.

##See Also

* [`LongGrass` (Material)](LongGrass \(Material\))