> Were you looking for [_Materials_](Materials) setting [`IndoorOutdoor`](IndoorOutdoor)?

##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms)

The `Outdoor` requirement prevents a [Room](Rooms) from being placed indoors.

##Syntax

The setting is used in `materials.txt` and must be within a `BEGIN Room ...` definition block. It can be used only once per definition block.


```
    BEGIN Requirement Type Outdoor END
```

##Example

See Syntax above.

##Notes

The user will not be able to place the room indoors.

In the base game, only the [`Forestry` room](Forestry \(Room\)) has the `Outdoor` requirement.

###[`data/`](data)[`scripts/`](scripts)

Room requirements are not currently exposed by the scripting API :(

##See Also

* [`Requirement`](Requirement) [`Indoor`](Indoor)