##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms) ![Forestry](./ui/menus/rooms/Forestry.png)

The `Forestry` room must be placed outdoors and is used to grow `Tree` objects that can be cut down to produce `Log` consumables.

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

The settings of this room can be [changed](Rooms). For reference, here are the default settings it uses:

`BEGIN Room`

* [`Name`](Name) `Forestry`
* [`Research`](Research) `GroundsKeeping`
* `BEGIN` [`Requirement`](Requirement) `Type` [`MinimumSize`](MinimumSize) `x 5` `y 5` `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Outdoor`](Outdoor) `END`
* `BEGIN` [`Contraband`](Contraband) `Id` [`Saw`](Saw \(Equipment\)) `END`
* `BEGIN` [`Contraband`](Contraband) `Id` [`Axe`](Axe \(Equipment\)) `END`
* `BEGIN` [`Contraband`](Contraband) `Id` [`Spade`](Spade \(Equipment\)) `END`

`END`

###[`data/`](data)[`scripts/`](scripts)

See:

* [`.AssignedRoom`](obj.AssignedRoom)
* [`.Walls`](obj.Walls)

##Notes

...

##See Also

* [`Workshop` (Room)](Workshop \(Room\))
