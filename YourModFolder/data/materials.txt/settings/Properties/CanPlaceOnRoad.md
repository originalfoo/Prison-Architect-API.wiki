##Overview

The `CanPlaceOnRoad` property enables the associated object to be placed on roads. The [`RoadGate` door](RoadGate \(Door\)) is a good example.

##Syntax

This optional setting is used in `materials.txt` and must be within a `BEGIN Object ...` definition block. It can be used only once per definition block.


```
    Properties CanPlaceOnRoad
```

##Notes

By default all objects are implicitly prohibited from being placed on roads.

In [`scripts/`](scripts), the [`Object.Spawn()`](Object.Spawn\(\)) function ignores any placement restrictions and can place anything on a road, regardless of this setting.

##See Also

* [`materials.txt`](materials.txt):
  * [`BlockedBy`](BlockedBy)
  * [`BlockMovement`](BlockMovement)
  * [`BlockVisibility`](BlockVisibility)
  * [`Properties`](Properties) [`BuiltOnWall`](BuiltOnWall)
* [Consumables](Consumables):
  * [`ElectricalCable`](ElectricalCable \(Consumable\))
  * [`LargePipe`](LargePipe \(Consumable\))
  * [`SmallPipe`](SmallPipe \(Consumable\))
* [Doors](Doors):
  * [`RoadGate`](RoadGate \(Door\))
* [Materials](Materials):
  * [`Road`](Road \(Material\))
  * [`RoadCrossing`](RoadCrossing \(Material\))
  * [`RoadCrossingLeft`](RoadCrossingLeft \(Material\))
  * [`RoadCrossingRight`](RoadCrossingRight \(Material\))
  * [`RoadMarkings`](RoadMarkings \(Material\))
  * [`RoadMarkingsLeft`](RoadMarkingsLeft \(Material\))
  * [`RoadMarkingsRight`](RoadMarkingsRight \(Material\))