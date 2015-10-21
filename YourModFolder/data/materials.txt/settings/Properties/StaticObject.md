> Were you looking for [`Group`](Group) [`StaticObject`](Group) or [`BlockedBy`](BlockedBy) [`StaticObject`](Group)?

[![Objects](./ui/toolbar/Objects.png)](Objects) 
[![Utilities](./ui/toolbar/Utilities.png)](Utilities) 

##Overview

The `StaticObject` property defines the object to be a [static](Statics) (something that doesn't move) and adds two new options to its info panel: "Dismantle" and "Dump".

##Syntax

This optional setting is used in `materials.txt` and must be within a `BEGIN Object ...` definition block. It can be used only once per definition block.


```
    Properties StaticObject
```

##Example Mods

##Notes

When an object is dismantled, it is returned to `Storage` (Room).

When an object is dumped, it is converted to a `Garbage` object and then taken to the `Garbage` (Room) where it will later be collected by a truck and removed from the map.

The `Properties BlockMovement` setting can sometimes block workmen from dismantling/dumping an object.

###[`data/`](data)[`scripts/`](scripts)

##See Also

* [`BlockedBy`](BlockedBy) [`StaticObject`](Group)
* [`Group`](Group) [`StaticObject`](Group)
* [`Properties`](Properties) [`Garbage`](Garbage)
* [`Garbage` (Room)](Garbage \(Room\))
* [`.Garbage`](obj.Garbage)