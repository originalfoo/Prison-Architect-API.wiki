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

It's not possible to define if a room is owned by a specific gang when created. For example, the [`Security room`](Security \(Room\)) starts out being owned by the `Guard` gang (white) - that seems to be hard-coded in to the base game for that room.

##See Also

* 