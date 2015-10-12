##Overview

The `BlockedBy` setting(s) state which groups of object will block placement or movement of the object being defined.

##Syntax

The setting is used in `materials.txt` and must be within a definition block. It can appear multiple times per definition block, once for each [`Group`](Group) as applicable.

```
    BlockedBy <group>
```

Where `<group>` is any valid [`Group`](Group) used in `materials.txt`.

##Examples

Most objects are blocked by `Wall`, `StaticObject` and `UtilityStation` groups, so you'll see this a lot:

```
    BlockedBy Wall
    BlockedBy StaticObject  
    BlockedBy UtilityStation
```

##Notes

In the case of [Entities](Entities) and [Vehicles](Vehicles), `BlockedBy` restricts their placement and movement. For all other object types, `BlockedBy` only affects placement.

##See Also

* [`Group`](Group)