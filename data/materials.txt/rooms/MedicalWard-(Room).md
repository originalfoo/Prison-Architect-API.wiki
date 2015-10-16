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

You can't script the room itself, but there's quite a bit of stuff you can do with the objects that go in it:

* [`.AssignedRoom`](obj.AssignedRoom)
* [`.Damage`](obj.Damage)
* [`.HealingJobId`](obj.HealingJobId)
* [`.LastTreated`](obj.LastTreated)
* [`.Loaded`](obj.Loaded)
* [`.Slot0..7`](obj.Slot0..7)
* [`.StatusEffects`](obj.StatusEffects)
* [`.GetNearbyObjects()`](obj.GetNearbyObjects\(\))

##Notes

If an [entity](Entities) is [injured](obj.Damage), or sometimes due to a [`.StatusEffect`](obj.StatusEffect), they will be [`.Carried`](obj.Carried) (usually by a [`Guard` entity](Guard \(Entity\)), but sometimes by a [`Doctor` entity](Doctor \(Entity\)) if all `Guard` are busy and there is an idle `Doctor`) to the nearest available [`MedicalBed`](MedicalBed \(Object\)) in a `MedicalWard`.

Note: If an entity's `.Damage` reaches `100`, they are dead and will instead be taken to the `Morgue` room.

Once at the `MedicalBed` they will be put in to [.Slot0](obj.Slot0..7) (_need to confirm slot number_) and the `MedicalBed` will start healing them (by reducing their [`.Damage`](obj.Damage) at a faster rate).

Note: A entity's `.Damage` will automatically reduce over time even if they aren't on a `MedicalBed`. All the `MedicalBed` is doing is speeding up the process.

Once the `.Damage` gets to `0`, the entity is fully healed and can leave the `MedicalBed`. If they are a `Prisoner` they will usually need escorting (depends on security zoning) out of the `MedicalWard` by a `Guard`.

##See Also

* [`Morgue` (Room)](Morgue \(Room\)) - I see dead people