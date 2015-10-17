##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![PavingStone](./ui/menus/materials/PavingStone.png)

The `PavingStone` material is an outdoor surface with fast movement speed. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `PavingStone`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`MoveCost`](MoveCost) `1.30000`
* [`SoftEdged`](SoftEdged) `0`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 20` `y 4` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

This material is automatically placed around `PerimeterWall` tiles. `Gravel` might have been a better choice IMHO (much slower = harder for prisoner to escape).

Frankly, `PavingStone` is one of the most ugly materials going due to it's blurry edges compared to `ConcreteTile` etc.

##See Also

* [`ConcreteTile` (Material)](ConcreteTile \(Material\)) - slower, but a lot nicer to look at. Mmmm. Concrete...
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))