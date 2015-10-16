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
* [`.Damage`](obj.Damage)

##Notes

If an [entity](Entities) reaches a [.Damage](obj.Damage) of `100` they die and will remain at their current location until they can be taken to the `Morgue`.

In order to be taken to the `Morgue` there must be an unused [`MorgueSlab` objects](MorgueSlab \(Object\)) in it. Once a `MorgueSlab` becomes available, a [`Guard` entity](Guard \(Entity\)) will carry the dead entity to the `Morgue` and place it on the `MorgueSlab`. A [`Hearse`](Hearse \(Vehicle\)) will arrive and it's driver (_which entity type?_) will collect the dead body from the `Morgue`, take it to the hearse and then leave the map.

##See Also

* [`MedicalWard` (Room)](MedicalWard \(Room\)) - aka "Infirmary"