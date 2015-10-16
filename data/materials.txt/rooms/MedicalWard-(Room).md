##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms) ![MedicalWard](./ui/menus/rooms/MedicalWard.png)

The `MedicalWard` room (known in-game as "Infirmary") is used to heal injured [Entities](Entities). 

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

The settings of this room can be [changed](Rooms). For reference, here are the default settings it uses:

`BEGIN Room`

* [`Name`](Name) `MedicalWard`
* [`Research`]() `Health`
* `BEGIN` [`Requirement`]() `Type` [`Indoor`]() `END`
* `BEGIN` [`Requirement`]() `Type` [`Object`]() `Id` [`MedicalBed`]() `END`
* `BEGIN` [`Contraband`]() `Id` [`Needle`]() `END`
* `BEGIN` [`Contraband`]() `Id` [`Poison`]() `END`
* `BEGIN` [`Contraband`]() `Id` [`Medicine`]() `END`
* `BEGIN` [`Contraband`]() `Id` [`Scissors`]() `END`

`END`

###[`data/`](data)[`scripts/`](scripts)

See:

* [`.AssignedRoom`](obj.AssignedRoom)
* [`.Walls`](obj.Walls)

##Notes

...

##See Also

* [`` (Room)]( \(Room\))
