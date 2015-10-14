##Overview

The `BlockedBy` setting(s) state which groups of object will block placement or movement of the object being defined.

##Syntax

The optional setting is used in `materials.txt` and must be within a definition block. It can appear multiple times per definition block, once for each [`Group`](Group) as applicable.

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

If no `BlockedBy` settings are defined, your item defaults to not being blocked by anything.

> There was also an additional group which seems to have been removed (from the game's `materials.txt` anyway) sometime between Alpha 34 and the initial 1.0 release:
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

In the case of [Entities](Entities), `BlockedBy` restricts their placement and movement. For all other object types, `BlockedBy` only affects placement.

Items with [`RenderDepth`](RenderDepth) `3` are not usually blocked by `StaticObject` but are blocked by `UtilityStation` and `Wall`.

##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

When spawning items with [`Object.Spawn()`](Object.Spawn\(\)), or changing [`.Pos`](obj.Pos), the `BlockedBy` settings are completely ignored. However, when using [`.NavigateTo()`](obj.NavigateTo\(\)) or [`.PlayerOrderPos`](obj.PlayerOrderPos), the normal restrictions apply.

Tip: Scripts can search for certain collections of object (see [`.GetNearbyObjects()`](obj.GetNearbyObjects\(\))) and materials (see [`Object.GetMaterial()`](Object.GetMaterial\(\))).

##See Also

* [`Group`](Group)
* [`Properties`](Properties) [`BlockMovement`](BlockMovement)