##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![WoodenFloor](./ui/menus/materials/WoodenFloor.png)

The `WoodenFloor` material is a hugely popular indoor floor covering with normal movement speed. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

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

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

Ideal flooring for most rooms, especially those with `BrickWall` around them. This prison is starting to look more comfortable than my own home. I wish my home had a canteen. A drinks machine would be nice too. Not sure about sharing my shower with a herd of naked blokes though...

##See Also

* [`Brick` (Consumable)](Brick \(Consumable\))