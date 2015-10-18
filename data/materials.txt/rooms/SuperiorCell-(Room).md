##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms) ![SuperiorCell](./ui/menus/rooms/SuperiorCell.png)

The `SuperiorCell` room provides superior long-term accommodation for prisoners, just like the room you are sitting in now. 

##Modding

See [Rooms - Modding](Rooms#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Room:

`BEGIN Room`

* [`Name`](Name) `SuperiorCell`
* [`Capturable`](Capturable) `true`
* `BEGIN` [`Requirement`](Requirement) `Type` [`MinimumSize`](MinimumSize) `x 4` `y 4` `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Enclosed`](Enclosed) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Indoor`](Indoor) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`SuperiorBed `](SuperiorBed \(Object\)) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`Toilet`](Toilet \(Object\)) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`ShowerHead`](ShowerHead \(Object\)) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`OfficeDesk`](OfficeDesk \(Object\)) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`Tv`](Tv \(Object\)) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`Bookshelf`](Bookshelf \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`Drain`](Drain \(Object\)) `END`

`END`

###Scripting

It's not currently possible to script the actual rooms themselves.

**[`data/`](data)[`scripts/`](scripts)**

* [`.AssignedRoom`](obj.AssignedRoom)
* [`.BookInCell`](BookInCell)
* [`.Cell`](obj.Cell)
* [`.CellId`](obj.CellId)
* [`.CellIdTimer`](obj.CellIdTimer)
* [`.FailedToFindCell`](obj.FailedToFindCell)
* [`.Hidden`](obj.Hidden)
* [`.IsNewIntake`](obj.IsNewIntake)
* [`.Naked`](obj.Naked)
* [`.Needs`](obj.Needs):
  * `.Bladder`
  * `.Bowel`
  * `.Clothing`
  * `.Comfort`
  * `.Family`
  * `.Food`
  * `.Freedom`
  * `.Hygiene`
  * `.Literacy`
  * `.Privacy`
  * `.Recreation`
  * `.Sleep`
* [`.RequiredCellType`](obj.RequiredCellType)
* [`.Shackled`](obj.Shackled)
* [`.TimeOfLastMisconduct`](obj.TimeOfLastMisconduct)
* [`.Walls`](obj.Walls)

##Notes

The `SuperiorCell` is an upgrade to a [`Cell`](Cell \(Room\)) with more space and more required objects (which in turn guarantees a decent room quality).

The `SuperiorBed` static, which can be produced in a [`Workshop` room](Workshop \(Room\)), will require a [`PrisonerUniform` consumable](PrisonerUniform \(Consumable\)) per day (only if a `Prisoner` entity is likely to be sleeping in it that night), reducing the `Prisoner` `.Needs.Clothing`.

If a prisoner is on "Lockdown" then [`Guard` entities](Guard \(Entity\)) will deliver food to them to reduce their `.Needs.Food`.

If the `Prisoner` is determined to escape, they may start digging an escape `Tunnel` underneath the `Toilet` in their `SuperiorCell`. To detect the `Tunnel`, `Guard` entities will need to search the room, and ideally specifically search the `Toilet`, or alternatively a [`Dog`](Dog \(Entity\)) will need to detect it while on [`.Patrol`](obj.Patrol). The exposed `Tunnel` can then be removed using the [`RemoveTunnels` command](RemoveTunnels \(Material\)).

##See Also

* [Rooms](Rooms):
  * [`Deliveries`](Deliveries \(Room\)) - new `PrisonerUniform` consumables delivered here, and also `SuperiorBed` statics if you're not producing them in a `Workshop`
  * [`Laundry`](Laundry \(Room\)) - existing `PrisonerUniform` consumables come from here
  * [`Solitary`](Solitary \(Room\))
  * [`HoldingCell`](SuperiorCell \(Room\))
* Other Sites:
  * [Cell Quality - Prison Architect Wikia](http://prison-architect.wikia.com/wiki/Cell_Quality)