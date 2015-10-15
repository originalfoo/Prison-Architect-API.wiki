##Overview

The `ClearIndoorArea` material is a command that removes all Objects, Equipment and Materials from an area within a building, leaving behind just the floor and walls.

##[`data/`](data)[`materials.txt`](materials.txt)

`BEGIN Material`

* [`Name`](Name) `ClearIndoorArea`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 3` `END`

`END`

##[`data/`](data)[`scripts/`](scripts)

Doesn't seem to be scriptable in any way.

##Notes

The command is accessed from the ? menu and then the player drags across the area they want to clear. [`Workmen`](Workmen \(Entity\)) will then come and dump the contents of that area.

##See Also

* [`Demolish` (Material)](Demolish \(Material\))
* [`DemolishWalls` (Material)](DemolishWalls \(Material\))
* [`RemoveTunnels` (Material)](RemoveTunnels \(Material\))