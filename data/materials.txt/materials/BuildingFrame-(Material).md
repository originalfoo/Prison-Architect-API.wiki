##Overview

The `BuildingFrame` material is used as an automatic intermediary step between placing building foundations (`Building` and `BuildingConcrete`) and the fully constructed building (`ConcreteFloor`, `BrickWall` or `ConcreteWall`, and `Light` placement if enabled).

##[materials.txt](materials.txt)

##Notes

Sequence is: Place foundations > Build frame > Finish construction (floor, walls and lights)

If there isn't a [door](Doors) or other gap in the walls, the building construction won't complete; in this scenario the `BuildingFrame` will remain indefinitely until a door is placed.

##[Scripting](Object Scripting Guide)

See [`Object.GetMaterial()`](Object.GetMaterial\(\))

##See Also

* [`Building`](Building \(Material\)) - foundations
* [`BuildingConcrete`](BuildingConcrete \(Material\)) - foundations
* [`ConcreteFloor`](ConcreteFloor \(Material\))
* [`BrickWall`](BrickWall \(Material\))
* [`ConcreteWall`](ConcreteWall \(Material\))
* `Light`