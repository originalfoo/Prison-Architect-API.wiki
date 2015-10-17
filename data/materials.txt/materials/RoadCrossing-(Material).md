##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![RoadCrossing](./ui/menus/materials/RoadCrossing.png)

The `RoadCrossing` material is a road texture used to depict pedestrian crossings. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `RoadCrossing`
* [`ConstructionTime`](ConstructionTime) `-1` - removes it from the menus
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `SingleSprite`
* [`NumSprites`](NumSprites) `2` - error: should be `1`
* [`SoftEdged`](SoftEdged) `-1`
* `BEGIN` [`Sprite0`](SpriteN) `x 15` `y 16` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

This material is not present on the menus and thus cannot be placed in-game.

When repeated several times, it gives the appearance of a [zebra crossing](https://en.wikipedia.org/wiki/Zebra_crossing).

Two other materials are used at either end of the crossing: `RoadCrossingLeft` and `RoadCrossingRight`

It's not clear whether these materials are painted on top of existing `Road`, or used instead of `Road`.

##See Also

* [`Concrete` (Consumable)](Concrete \(Consumable\))
* [`Road` (Material)](Road \(Material\))
* [`RoadCrossingLeft` (Material)](RoadCrossingLeft \(Material\))
* [`RoadCrossingRight` (Material)](RoadCrossingRight \(Material\))
* [`RoadMarkings` (Material)](RoadMarkings \(Material\))
* [`RoadMarkingsLeft` (Material)](RoadMarkingsLeft \(Material\))
* [`RoadMarkingsRight` (Material)](RoadMarkingsRight \(Material\))