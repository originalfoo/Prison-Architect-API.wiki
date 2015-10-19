##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials) [![Materials](./ui/toolbar/Materials.png)](Materials)

This `MoveCost` setting is only applicable to [Materials](Materials) and determines what effects the material has on the walking speed of [Entities](Entities).

![MoveCost](./YourModFolder/data/materials.txt/settings/MoveCost.png)

##Syntax

This optional setting is used in `materials.txt` and must be within a [`BEGIN Material...`](Materials) definition block. The setting can be used only once per definition block.

```
    MoveCost <number>
```

Where `<number>` is a multiplier of the entities base movement speed:

* < `1` = Slow
* `1` = Normal
* > `1` = Fast

Defaults to `1`.

##Example

Slow (half speed)...

```
    MoveCost 0.5
```

Speeds of materials in base game...

![MaterialSpeeds](./YourModFolder/data/materials.txt/materials/MaterialSpeeds.png)

##Example Mods

##Notes

When hovering over the material in the "Foundations" menu, you'll see "Slow", "Normal" or "Fast" in the tooltip, which is a direct result of this setting.

The `MoveCost` setting is primarily used on non-blocking materials (see `BlockMovement`). However, it can be used on walls, most notably the [`PerimeterWall` (Material)](PerimeterWall \(Material\)).

It appears that `MoveCost` also affects the speed of prisoners trying to tunnel under the material (which makes sense). This is probably why `PerimeterWall`, which is known to be difficult to tunnel under, has a `MoveCost` of `0.1` (very slow).

It now becomes apparent that all those fast-moving floors you've been putting in your prison probably aren't such a great idea after all...

##See Also

* [`IndoorOutdoor`](IndoorOutdoor)
* [`BlockMovement`](BlockMovement)
* [`MoveSpeedFactor`](MoveSpeedFactor)
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))
* [`RemoveTunnels ` (Material)](RemoveTunnels \(Material\))