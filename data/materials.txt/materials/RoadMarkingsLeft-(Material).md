##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![RoadMarkingsLeft](./ui/menus/materials/RoadMarkingsEdge.png)

The `RoadMarkingsLeft` material is a road texture used to depict the curb and thin line along the left edge of a road. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `RoadMarkingsLeft`
* [`ConstructionTime`](ConstructionTime) `-1` - removes it from the menus
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 17` `y 6` `END`
* `BEGIN` [`Sprite0`](SpriteN) `x 1` `y 2` `END`

`END`

##Notes

This material is not present on the menus and thus cannot be placed in-game.

Two other materials are used to depict road markings: `RoadMarkings` and `RoadMarkingsRight`

Use `RoadCrossingLeft` instead if there is a `RoadCrossing` in that location.

It's not clear whether these materials are painted on top of existing `Road`, or used instead of `Road`.

##See Also

* [`Concrete` (Consumable)](Concrete \(Consumable\))
* [`Road` (Material)](Road \(Material\))
* [`RoadCrossing` (Material)](RoadCrossing \(Material\))
* [`RoadCrossingLeft` (Material)](RoadCrossingLeft \(Material\))
* [`RoadCrossingRight` (Material)](RoadCrossingRight \(Material\))
* [`RoadMarkings` (Material)](RoadMarkings \(Material\))
* [`RoadMarkingsRight` (Material)](RoadMarkingsRight \(Material\))