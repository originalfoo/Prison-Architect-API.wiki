> Were you looking for [_Object script global_](Objects \(Global\)) or [_Objects_](Objects) category?

##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms)

The `Object` requirement prevents a [Room](Rooms) from becoming active until the required object has been constructed within it.

##Syntax

The setting is used in `materials.txt` and must be within a `BEGIN Room ...` definition block. It can be used multiple times per definition block, once per required `<objectId>`.


```
    BEGIN Requirement Type Object Id <objectId> END
```

Where `<objectId>` specifies an [Object](Objects) that the room requires.

##Example

Taken from the [`Library` room](Library \(Room\)):

```
    BEGIN Requirement Type Object Id LibraryBookshelf END
    BEGIN Requirement Type Object Id SortingTable     END
```

##Notes

The room will not become active unless all specified objects have been fully constructed within it.

A red warning indicator will appear over any rooms not meeting the requirement.

###[`data/`](data)[`scripts/`](scripts)

Room requirements are not currently exposed by the scripting API :(

##See Also

* [`Requirement`](Requirement) [`AdjacentObject *`](AdjacentObject)
* [`LikelyObject ... *`](LikelyObject)