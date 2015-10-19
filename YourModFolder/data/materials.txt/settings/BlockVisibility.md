##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials) [![Materials](./ui/toolbar/Materials.png)](Materials)

The `BlockVisibility` setting is only applicable to [Materials](Materials) and determines whether the material blocks visibility of entities.

##Syntax

This optional setting is used in `materials.txt` and must be within a [`BEGIN Material...`](Materials) definition block. The setting can be used only once per definition block.

```
    BlockVisibility true|false
```

When `true`, entities will not be able to see past the material, even if the fog of war is cleared.

Defaults to `false`.

##Example

```
    BlockVisibility true
```

##Example Mods

##Notes

This setting is only used on wall-like materials (but not fence-like materials which you could see through).

When visibility is blocked, it also affects ranged [Weapons](Weapons).

##See Also

* [`BlockMovement`](BlockMovement)
* [`ViewRange`](ViewRange)