##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms)

The `Enclosed` requirement prevents a [Room](Rooms) from becoming active until it has walls and at least one door on all adjacent tiles.

##Syntax

The setting is used in `materials.txt` and must be within a `BEGIN Room ...` definition block. It can be used only once per definition block.


```
    BEGIN Requirement Type Enclosed END
```

##Example

See Syntax above.

##Notes

A red warning indicator will appear over any un-enclosed rooms that have this requirement.

###[`data/`](data)[`scripts/`](scripts)

Room requirements are not currently exposed by the scripting API :(

##See Also

* [`Requirement`](Requirement) [`Secure`](Secure)