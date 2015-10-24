##Overview

The `Pos` property is available on all [Objects](Objects) and defines their map position.

##Syntax

The property is a [Location table](Location table) with `.x` and `.y` properties.

```lua
-- get:
local x, y = someObj.Pos.x, someObj.Pos.y -- <numbers>

-- set:
someObj.Pos.x, someObj.Pos.y = <x>, <y>
```

##Example

```lua
this.Pos.x = this.Pos.x + 1 -- move one tile east
```

##Notes

The top-left corner of the map is always at `x`,`y` of `0`,`0` - even after purchasing a land expansion.

![MapSize](./YourModFolder/data/scripts/MapSize.png)

If a land expansion to the north or west is purchased, everything on the map will change position because the `0`,`0` origin point will be moved to the new top-left corner. Bear this in mind for scripts that cache map locations.

When setting the `Pos` values, [`BlockedBy`](BlockedBy) and [`BlockMovement`](BlockMovement) settings are completely ignored - you could quite easily move something on to a wall, the road, a lake, etc. If you want to avoid that, use [`Object.GetMaterial()`](Object.GetMaterial\(\)) to determine the material at the location, and have a lookup table defining which [Materials](Materials) your object can be placed on.

##See Also