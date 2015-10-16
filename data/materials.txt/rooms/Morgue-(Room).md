##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms) ![Morgue](./ui/menus/rooms/Morgue.png)

The `Morgue` room is where dead people wait patiently for their `Hearse` taxis. 

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

The settings of this room can be [changed](Rooms). For reference, here are the default settings it uses:

`BEGIN Room`

* [`Name`](Name) `Morgue`
* [`Research`](Research) `Health`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Indoor`](Indoor) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`MorgueSlab`](MorgueSlab \(Object\)) `END`
* `BEGIN` [`Contraband`](Contraband) `Id` [`Scissors`](Scissors \(Equipment\)) `END`
* `BEGIN` [`Contraband`](Contraband) `Id` [`Knife`](Knife \(Equipment\)) `END`

`END`

###[`data/`](data)[`scripts/`](scripts)

The room itself can't be scripted, but you can interact with objects within it:

* [`.AssignedRoom`](obj.AssignedRoom)
* [`.Damage`](obj.Damage) - `100` or above means the entity is dead

##Notes

If there are available [`MorgueSlab` objects](MorgueSlab \(Object\)) in the `Morgue`, then [`Guard` entities](Guard \(Entity\)) will carry [dead](obj.Damage) [entities](Entities) to the `Morgue` and place them on the `MorgueSlab`. A [`Hearse`](Hearse \(Vehicle\)) will be called and it's driver (_which entity type?_) will come and collect the dead body, take it to the hearse and then leave the map.

##See Also

* [`MedicalWard` (Room)](MedicalWard \(Room\)) - aka "Infirmary"