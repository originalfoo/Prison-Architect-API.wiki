##Overview

The `CancelJobs` material is used by the player as a tool to remove walls.

##[materials.txt](materials.txt)

`BEGIN Material`

* [`Name`](Name) `CancelJobs`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 3` `END`

`END`

##Notes

This tool is placed via right-clicking foundation- or material-related jobs on the map.

When placed, it immediately removes the jobs on the same map tile. 

##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

Doesn't seem to be scriptable in any way.

##See Also

* meh.