##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Gravel](./ui/menus/materials/Gravel.png)

The `Gravel` material is an outdoor surface with slow movement speed. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `Gravel`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`MoveCost`](MoveCost) `0.70000`
* [`SoftEdged`](SoftEdged) `1`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`
* [`SpriteOverlayScale`](SpriteOverlayScale) `3`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 20` `y 4` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

Looks fairly decent next to `Road` material and sometimes around `Grass`. In fact, you could put it between a `Stone` path and the `Grass` to stop people walking on the grass. Genius!

##See Also

* [`Grass` (Material)](Grass \(Material\))
* [`Road` (Material)](Road \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))