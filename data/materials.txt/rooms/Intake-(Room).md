##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms) ![Intake](./ui/menus/rooms/Intake.png)

The `Intake` room (known in-game as "Reception") is where new prisoners are taken when they first arrive at the prison. 

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

The settings of this room can be [changed](Rooms). For reference, here are the default settings it uses:

`BEGIN Room`

* [`Name`](Name) `Intake`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Indoor`](Indoor) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`OfficeDesk`](OfficeDesk) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`Table`](Table) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`Chair`](Chair) `END`

`END`

###[`data/`](data)[`scripts/`](scripts)

See:

* [`.AssignedRoom`](obj.AssignedRoom)
* [`.Walls`](obj.Walls)

##Notes

...

##See Also

* [`` (Room)]( \(Room\))
