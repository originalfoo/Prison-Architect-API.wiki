> Possible errata: `Capturable` might be defining a room to be a cell, rather than anything to do with gangs.

##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms)

The `Capturable` setting determines whether a [Room](Rooms) can be captured by gangs.

##Syntax

This optional setting is used in `materials.txt` and must be within a `BEGIN Room ... *` definition block. It can be used only once per definition block.


```
    Capturable true|false
```

If `true` then the room can be captured by gangs. If `false`, the room cannot be captured.

Defaults to `false`.

##Example

```
    Capturable true
```

##Scripting

**[`data/`](data)[`scripts/`](scripts):**

* todo

##Notes

In the base game, the [`Security room`](Security \(Room\)) is hard-coded to be capturable and being initially owned by the `Guard` gang (white).

The following rooms are defined as being `Capturable` in the base game:

* [`Cell`](Cell \(Room\))
* [`SuperiorCell`](SuperiorCell \(Room\))
* [`HoldingCell`](HoldingCell \(Room\))

##See Also
