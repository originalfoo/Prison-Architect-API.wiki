##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![RoadMarkingsRight](./ui/menus/materials/RoadMarkings.png)

The `RoadMarkingsRight` material is a road texture used to depict the thin line along the right edge of a road. 

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `RoadMarkingsRight`
* [`ConstructionTime`](ConstructionTime) `-1` - removes it from the menus
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 18` `y 6` `END`
* `BEGIN` [`Sprite0`](SpriteN) `x 1` `y 2` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

This material is not present on the menus and thus cannot be placed in-game.

Two other materials are used to depict road markings: `RoadMarkingsLeft` and `RoadMarkings`

Use `RoadCrossingRight` instead if there is a `RoadCrossing` in that location.

It's not clear whether these materials are painted on top of existing `Road`, or used instead of `Road`.

##See Also

* [`Concrete` (Consumable)](Concrete \(Consumable\))
* [`Road` (Material)](Road \(Material\))
* [`RoadCrossing` (Material)](RoadCrossing \(Material\))
* [`RoadCrossingLeft` (Material)](RoadCrossingLeft \(Material\))
* [`RoadCrossingRight` (Material)](RoadCrossingRight \(Material\))
* [`RoadMarkings` (Material)](RoadMarkings \(Material\))
* [`RoadMarkingsLeft` (Material)](RoadMarkingsLeft \(Material\))