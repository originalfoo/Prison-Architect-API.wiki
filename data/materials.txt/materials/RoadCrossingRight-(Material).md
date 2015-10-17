##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![RoadCrossingRight](./ui/menus/materials/RoadCrossing.png)

The `RoadCrossingRight` material is a road texture used to depict the right-end of pedestrian crossings. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `RoadCrossingRight`
* [`ConstructionTime`](ConstructionTime) `-1` - removes it from the menus
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `SingleSprite`
* [`NumSprites`](NumSprites) `2` - error: should be `1`
* [`SoftEdged`](SoftEdged) `-1`
* `BEGIN` [`Sprite0`](SpriteN) `x 18` `y 16` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

This material is not present on the menus and thus cannot be placed in-game.

Two other materials are used to depict crossings: `RoadCrossingLeft` and `RoadCrossing`

It's not clear whether these materials are painted on top of existing `Road`, or used instead of `Road`.

##See Also

* [`Concrete` (Consumable)](Concrete \(Consumable\))
* [`Road` (Material)](Road \(Material\))
* [`RoadCrossing` (Material)](RoadCrossing \(Material\))
* [`RoadCrossingLeft` (Material)](RoadCrossingLeft \(Material\))
* [`RoadMarkings` (Material)](RoadMarkings \(Material\))
* [`RoadMarkingsLeft` (Material)](RoadMarkingsLeft \(Material\))
* [`RoadMarkingsRight` (Material)](RoadMarkingsRight \(Material\))