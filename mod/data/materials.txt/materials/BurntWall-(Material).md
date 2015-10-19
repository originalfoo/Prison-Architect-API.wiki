##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials) ![BurntWall](./ui/menus/materials/BurntWall.png)

The `BurntWall` material is is a special kind of wall that is automatically overlaid on walls that have suffered prolonged exposure to `Fire`. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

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

##Notes

`BurntWall` is not flammable.

The material is overlaid on top of existing walls to blacken them. It uses the various [`RoadMarkings`](RoadMarkings \(Material\)) sprites with random [`Rubble`](Rubble \(Garbage\)) placed on top.

The `ObjectRequired` causes deliveries of `Brick` to be made, possibly to ensure that stocks are available for subsequent rebuilding of walls.

##See Also

* [Settings](materials.txt):
  * [`Group`](Group) [`Wall`](Group) ?
* [Materials](Materials):
  * [`BurntFloor`](BurntFloor \(Material\))
* [Consumables](Consumables):
  * [`Brick`](Brick \(Consumable\))
* [Special Effects](Special Effects):
  * [`Fire`](Fire \(Special Effect\))