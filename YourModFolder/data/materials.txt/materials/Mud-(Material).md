##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Mud](./ui/menus/materials/Mud.png)

The `Mud` material is an outdoor terrain with slow movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `Mud`
* [`ConstructionTime`](ConstructionTime) `-1.00000` - prevents it appearing on menu
* [`MoveCost`](MoveCost) `0.70000`
* [`SoftEdged`](SoftEdged) `1`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `GrassTurf`
* [`SpriteType`](SpriteType) `RandomArea`
* [`SpriteOverlayScale`](SpriteOverlayScale) `4`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 25` `y 8` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##Notes

Does not appear on menu in-game and thus not placeable by player.

##See Also

* [`Sand` (Material)](Sand \(Material\))
* [`Dirt` (Material)](Dirt \(Material\))