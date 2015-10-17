##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Water](./ui/menus/materials/Water.png)

The `Water` (as in lake) material is an outdoor terrain with extremely slow movement speed and is movement blocking.

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `Water`
* [`ConstructionTime`](ConstructionTime) `-1.00000` - removes it from the menu
* [`SpriteType`](SpriteType) `RandomArea`
* [`BlockMovement`](BlockMovement) `true`
* [`MoveCost`](MoveCost) `0.10000`
* [`SoftEdged`](SoftEdged) `1`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 26` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 6` `y 1` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

Used by the auto-generated lakes option when starting a new prison.

Slow movement speed makes it very difficult to tunnel under.

Does not appear on the menu so player cannot place it in-game (which is probably a good thing as once replaced it seems impossible to remove).

##See Also

* meh.