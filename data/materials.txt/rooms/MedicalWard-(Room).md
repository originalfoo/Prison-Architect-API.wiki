##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms) ![MedicalWard](./ui/menus/rooms/MedicalWard.png)

The `MedicalWard` room (known in-game as "Infirmary") is used to heal injured [Entities](Entities). 

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

The settings of this room can be [changed](Rooms). For reference, here are the default settings it uses:

`BEGIN Room`

* [`Name`](Name) `MedicalWard`
* [`Research`](Research) `Health`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Indoor`](Indoor) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`MedicalBed`](MedicalBed \(Object\)) `END`
* `BEGIN` [`Contraband`](Contraband) `Id` [`Needle`](Needle \(Equipment\)) `END`
* `BEGIN` [`Contraband`](Contraband) `Id` [`Poison`](Poison \(Equipment\)) `END`
* `BEGIN` [`Contraband`](Contraband) `Id` [`Medicine`](Medicine \(Equipment\)) `END`
* `BEGIN` [`Contraband`](Contraband) `Id` [`Scissors`](Scissors \(Equipment\)) `END`

`END`

###[`data/`](data)[`scripts/`](scripts)

See:

* [`.AssignedRoom`](obj.AssignedRoom)
* [`.Walls`](obj.Walls)

##Notes

...

##See Also

* [`Morgue` (Room)](Morgue \(Room\)) - I see dead people