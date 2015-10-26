##Overview

[![Entities](./ui/toolbar/Staff.png)](Entities) [![Statics](./ui/toolbar/Objects.png)](Statics) [![Utilities](./ui/toolbar/Utilities.png)](Utilities)

The `BlockedBy` setting(s) state which groups of object will block placement or movement of the [Object](Objects) being defined.

##Syntax

This optional setting is used in `materials.txt` and must be within a `BEGIN Object...` definition block. It can appear multiple times per definition block, once for each `<groupId>` as applicable.

```
    BlockedBy <group>
```

Where `<group>` is any valid [`Group`](Group) used in `materials.txt`:

* `Cable` - the large manually placed power cables
* `LargePipe`
* `SmallPipe`
* `StaticObject`
* `UtilityStation`
* `Wall`

If no `BlockedBy` settings are defined, the item can be placed anywhere, except...

* [Road (Material)](Road \(Material\)) - [Statics](Statics) and [Utilities](Utilities) can't be placed on roads unless they have the [`Properties`](Properties) [`CanPlaceOnRoad`](CanPlaceOnRoad) setting
* [Water (Material)](Water \(Material\)) (as in lakes) - nothing can be placed on or move on lakes. Ever.
* Map border - nothing can be placed on the map border, although entities seem able to walk on it

> An additional group seems to have been remove sometime between Alpha 35 and 1.0:
>
> * `MustBeOutdoors` - required that the object had to be outdoors
>
> This value seems to have been replaced by `Requirement Type Outdoor` on [Rooms](Rooms), and there no longer seems to be a way to require that certain objects are placed outdoors.

##Examples

Most objects are blocked by `Wall`, `StaticObject` and `UtilityStation` groups, so you'll see this a lot:

```
    BlockedBy Wall
    BlockedBy StaticObject  
    BlockedBy UtilityStation
```

##Notes

For [Entities](Entities), `BlockedBy` restricts their placement _and_ movement. For all other object types, `BlockedBy` only affects placement.

[Vehicles](Vehicles) seem to completely ignore the `BlockedBy` setting. They're driving down that road no matter what, unless a [`RoadGate` (Door)](RoadGate \(Door\)) stops them.

In the base game:

* [Objects](Objects) with [`RenderDepth`](RenderDepth) `3` or above are not usually blocked by `StaticObject` but are blocked by `UtilityStation` and `Wall`.
* The [`PowerStation`](PowerStation \(Utility\)) and [`WaterPumpStation`](WaterPumpStation \(Utility\)) are blocked by all [groups](Group).

**[`data/`](data)[`scripts/`](scripts)**

When spawning items with [`Object.Spawn()`](Object.Spawn\(\)), or changing [`.Pos`](obj.Pos), the `BlockedBy` settings are completely ignored. However, when using [`.NavigateTo()`](obj.NavigateTo\(\)) or [`.PlayerOrderPos`](obj.PlayerOrderPos), the normal restrictions apply.

Tip: Scripts can search for certain collections of object (see [`.GetNearbyObjects()`](obj.GetNearbyObjects\(\))) and materials (see [`Object.GetMaterial()`](Object.GetMaterial\(\))).

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`Group`](Group)
  * [Objects](Objects):
    * [`Properties`](Properties) [`BlockMovement`](BlockMovement)
  * [Materials](Materials):
    * [`BlockMovement`](BlockMovement)
  * [Rooms](Rooms):
    * [`Requirement`](Requirement) [`Indoor`](Indoor)
    * [`Requirement`](Requirement) [`Outdoor`](Outdoor)