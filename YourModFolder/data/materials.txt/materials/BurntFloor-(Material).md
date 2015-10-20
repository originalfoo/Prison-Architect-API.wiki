##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials) ![BurntFloor](./ui/menus/materials/BurntFloor.png)

The `BurntFloor` material is is a special material that automatically spawns on areas of ground or floor that have suffered prolonged exposure to [`Fire`](Fire \(Special Effect\)). 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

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

See [`Object.GetMaterial()`](Object.GetMaterial\(\))

##Notes

`BurntFloor` is not flammable.

The material is overlaid on top of existing ground or floor tiles to blacken them. `BurntFloor` uses the same texture as `Gravel`, but the soft edges make it appear blurred.

The `ObjectRequired` causes deliveries of `Concrete` to be made, possibly to ensure that stocks are available for subsequent rebuilding of walls.

##See Also

* [Materials](Materials):
  * [`BurntFloor`](BurntFloor \(Material\))
* [Consumables](Consumables):
  * [`Concrete`](Concrete \(Consumable\))
* [Special Effects](Special Effects):
  * [`Fire`](Fire \(Special Effect\))