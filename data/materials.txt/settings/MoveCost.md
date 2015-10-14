##Overview

This `MoveCost` setting is only applicable to [Materials](Materials) and determines what effects the material has on the walking speed of [Entities](Entities).

![MoveCost](./data/materials.txt/settings/MoveCost.png)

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

##Example Mods

##Notes

This setting is only applicable to non-blocking materials.

When hovering over the material in the "Foundations" menu, you'll see "Slow", "Normal" or "Fast" in the tooltip, which is a direct result of this setting.

##See Also

* [`IndoorOutdoor`](IndoorOutdoor)
* [`BlockMovement`](BlockMovement)
* [`MoveSpeedFactor`](MoveSpeedFactor)