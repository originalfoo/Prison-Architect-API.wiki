##Overview

The `BlockedBy` setting(s) state which categories of object will block placement or movement of the object being defined.

##Syntax

The setting is used in `materials.txt` and must be within a definition block. It can appear multiple times per definition block, once for each category.

```
    BlockedBy <category>
```

##Examples

Most objects are blocked by `Wall`, `StaticObject` and `UtilityStation` categories, so you'll see this a lot:

```
    BlockedBy Wall
    BlockedBy StaticObject  
    BlockedBy UtilityStation
```

##Notes

In the case of [Entities](Entities) and [Vehicles](Vehicles), `BlockedBy` restricts their placement and movement. For all other object types `BlockedBy` only affects placement.

##See Also

* 