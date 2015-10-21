##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Road](./ui/menus/materials/Road.png)

The `Road` material is an outdoor floor covering with normal movement speed. 

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `Road`
* [`ConstructionTime`](ConstructionTime) `10.0000`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 15` `y 6` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 2` `y 2` `END`

`END`

##Notes

Surprisingly, this material is used for roads. Amazing, I know.

A unique (and hard-coded) feature of this material is that [Objects](Objects) can't be placed on it unless they are given the [`Properties`](Properties) [`CanPlaceOnRoad`](CanPlaceOnRoad) setting. In the base game only a few objects have that setting:

* [`ElectricalCable` (Consumable)](ElectricalCable \(Consumable\))
* [`PipeLarge` (Consumable)](PipeLarge \(Consumable\))
* [`PipeSmall` (Consumable)](PipeSmall \(Consumable\))
* [`RoadGate` (Door)](RoadGate \(Door\))

Each map starts with a main road down the right hand side to allow [Vehicles](Vehicles) to deliver [Objects](Objects), remove [`Garbage`](Garbage) and [sell exports](Sellable). [Callouts](Callouts) also use the road. Another source of traffic is entities such as `Visitor` who travel to and from the prison on foot.

The first lane is at `x 90` and the second lane is at `x 93` on an un-extended map.

Vehicles travelling down the road have a [`.Speed`](obj.Speed) and [`.State`](obj.State).

##See Also

* [`Concrete` (Consumable)](Concrete \(Consumable\))
* [`RoadCrossing` (Material)](RoadCrossing \(Material\))
* [`RoadCrossingLeft` (Material)](RoadCrossingLeft \(Material\))
* [`RoadCrossingRight` (Material)](RoadCrossingRight \(Material\))
* [`RoadMarkings` (Material)](RoadMarkings \(Material\))
* [`RoadMarkingsLeft` (Material)](RoadMarkingsLeft \(Material\))
* [`RoadMarkingsRight` (Material)](RoadMarkingsRight \(Material\))