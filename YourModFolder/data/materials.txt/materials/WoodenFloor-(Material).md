##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![WoodenFloor](./ui/menus/materials/WoodenFloor.png)

The `WoodenFloor` material is a hugely popular indoor floor covering with normal movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `WoodenFloor`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`IndoorOutdoor`](IndoorOutdoor) `2`
* [`ObjectRequired`](ObjectRequired) `Brick`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 6` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##Notes

Ideal flooring for most rooms, especially those with `BrickWall` around them. This prison is starting to look more comfortable than my own home. I wish my home had a canteen. A drinks machine would be nice too. Not sure about sharing my shower with a herd of naked blokes though...

##See Also

* [Consumables](Consumables):
  * [`Brick` (Consumable)](Brick \(Consumable\))