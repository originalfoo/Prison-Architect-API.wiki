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
* [`.Age`](obj.Age) - can be used to determine age of trees
* [`.SubType`](obj.SubType) - determine tree growth stage

##Notes

The `Forrestry` room is the only room in the game that can must be built outdoors.

Once placed, [`Gardener` entities](Gardener \(Entity\)) will start planting trees in the "room". More trees will be automatically ordered as necessary. The trees will then grow to maturity at which point they'll be cut down to produce [`Log` consumables](Log \(Consumable\)).

If you have a [`Workshop` room](Workshop \(Room\)), the `Log` consumables can be processed in to [`Wood` consumables](Wood \(Consumable\)) on the `WorkshopSaw`, and the `Wood` consumable can then be processed in to a [`LuxuryBed` consumable](Wood \(LuxuryBed\)). If you have a mod that enables the [`SuperiorCell` room](SuperiorCell \(Room\)), or otherwise alters existing rooms to allow them to use `SuperiorBed`, you can start using those beds in your prison instead of selling them; otherwise the `SuperiorBed` consumable will be sold via the [`Exports` room](Exports \(Room\)).

If you don't have any `Log` processing facilities, the `Log` consumables will be sold via the `Exports` Room.

If you don't have an `Exports` room, stuff will just start piling up and your prison drown in excess consumables.

##See Also

* [`Workshop` (Room)](Workshop \(Room\))