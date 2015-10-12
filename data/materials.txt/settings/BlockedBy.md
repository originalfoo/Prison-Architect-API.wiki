##Overview

The `BlockedBy` setting(s) state which groups of object will block placement or movement of the object being defined.

##Syntax

The optional setting is used in `materials.txt` and must be within a definition block. It can appear multiple times per definition block, once for each [`Group`](Group) as applicable.

```
    BlockedBy <group>
```

Where `<group>` is any valid [`Group`](Group) used in `materials.txt`.

Objects default to not being blocked by anything.

##Examples

Most objects are blocked by `Wall`, `StaticObject` and `UtilityStation` groups, so you'll see this a lot:

```
    BlockedBy Wall
    BlockedBy StaticObject  
    BlockedBy UtilityStation
```

##Notes

In the case of [Entities](Entities) and [Vehicles](Vehicles), `BlockedBy` restricts their placement and movement. For all other object types, `BlockedBy` only affects placement.

##[Scripting](Object Scripting Guide)

The `BlockedBy` settings are not exposed to scripts, however they will block movement of scripted objects.

Scripts can, however, search for certain collections of object (see [`.GetNearbyObjects()`](obj.GetNearbyObjects\(\))) and also search for materials (see [`Object.GetMaterial()`](Object.GetMaterial\(\))).

##See Also

* [`Group`](Group)