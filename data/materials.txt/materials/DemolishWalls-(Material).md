##Overview

The `DemolishWalls` material appears on the "Foundations" menu and is used by the player as a tool to remove walls.

##[`data/`](data)[`materials.txt`](materials.txt)

`BEGIN Material`

* [`Name`](Name) `DemolishWalls`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 3` `END`

`END`

##[`data/`](data)[`scripts/`](scripts)

Doesn't seem to be scriptable.

##Notes

This tool can only be used on tiles that have wall materials (most likely determined by the `BlockMovement` setting on those materials).

When placed , the material acts as a job marker for [`Workman` entities](Workman \(Entity\)). Once the job is complete, any wall material on the same tile will be removed.

When exterior walls on buildings are demolished, they sometimes leave behind `ConcreteTile` flooring.

##See Also

* [`BrickWall`](BrickWall \(Material\))
* [`ConcreteTile`](ConcreteTile \(Material\))
* [`ConcreteWall`](ConcreteWall \(Material\))
* [`PerimeterWall`](PerimeterWall \(Material\))