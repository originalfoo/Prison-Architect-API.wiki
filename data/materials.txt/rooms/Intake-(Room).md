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
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`OfficeDesk`](OfficeDesk \(Object\)) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`Table`](Table \(Object\)) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`Chair`](Chair \(Object\)) `END`

`END`

###[`data/`](data)[`scripts/`](scripts)

* [`.AssignedRoom`](obj.AssignedRoom)

##Notes

Clean [`PrisonerUniform` consumables](PrisonerUniform \(Consumable\)) must be delivered to the [`Table` objects](Table \(Object\)) in the room ready for the next daily prisoner intake.

The daily intake [`Prisoner` entities](Prisoner \(Entity\)) are brought in by [`PrisonerBus`](PrisonerBus \(Vehicle\)). The bus drives down the road until it is horizontally aligned with the `Intake` room. Groups of [`.Shackled`](obj.Shackled) `Prisoner` then get off the bus and wait for [`Guard` entities](Guard \(Entity\)) to escort them to the `Intake` room.

Once in the `Intake` room, the `Prisoner` entities are strip-searched by a `Guard` entity and then given a clean `PrisonerUniform` consumable to wear. If [Contraband](contraband) is found during the search they will be taken to a [`Solitary` room](Solitary \(Room\)) (unless your prison policy states otherwise), otherwise they will be taken to the [`HoldingCell` room](HoldingCell \(Room\)) (unless there are available cells?)

##See Also

* [`HoldingCell` (Room)](HoldingCell \(Room\))
* [`Deliveries` (Room)](Deliveries \(Room\)) - new `PrisonerUniform` consumables delivered here
* [`Laundry` (Room)](Laundry \(Room\)) - existing `PrisonerUniform` consumables come from here