##Overview

Make an [Entity](Entities) travel to a given location.

##Syntax

```lua
--set:
someEntity.NavigateTo( <x>, <y> )

--get:
local currentDest = someEntity.Dest -- {x,y} | nil

--clear:
someEntity.ClearRouting()
```

Where `<x>` and `<y>` are numbers defining a map location.

##Example

##Notes

The destination specified must be accessible to the entity:

* It must be valid location on the map (ie. not outside the map)
 * _see [Location table](Location table) for details on map dimensions_
* The map tile must not contain a blocking object or material
 * _see [`BlockedBy`](BlockedBy) and [`BlockMovement`](BlockMovement) for details_

##See Also

* [`data/`](data)[`scripts/`](scripts):
 * [`.ClearRouting()`](obj.ClearRouting\(\))
 * [`.Dest`](obj.Dest)
 * [`.LeaveMap()`](obj.LeaveMap\(\))
 * [`.Patrol`](`obj.Patrol`)
 * [`.PlayerOrderPos`](obj.PlayerOrderPos)
 * [`.Pos`](obj.Pos)