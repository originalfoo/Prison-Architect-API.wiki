##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms) ![Cell](./ui/menus/rooms/Cell.png)

The `Cell` room provides long-term accommodation for prisoners. 

##Modding

See [Rooms - Modding](Rooms#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Room:

`BEGIN Room`

* [`Name`](Name) `Cell`
* [`Capturable`](Capturable) `true`
* `BEGIN` [`Requirement`](Requirement) `Type` [`MinimumSize`](MinimumSize) `x 2` `y 3` `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Enclosed`](Enclosed) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Indoor`](Indoor) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`Bed`](Bed \(Object\)) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`Toilet`](Toilet \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`JailDoor`](JailDoor \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`Bookshelf`](Bookshelf \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`Tv`](Tv \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`Window`](Window \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`Radio`](Radio \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`OfficeDesk`](OfficeDesk \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`Chair`](Chair \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`ShowerHead`](ShowerHead \(Object\)) `END`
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

Each [`Prisoner` entitie](Prisoner \(Entity\)) needs a `Cell` room. If they can't find a suitable cell (see [`.FailedToFindCell`](obj.FailedToFindCell) for more info), they will instead be taken to a [`HoldingCell` room](HoldingCell \(Room\)).

The more `LikelyObject` items you place in the `Cell`, the higher its room quality will be. A high quality `Cell` will cater to a vast range of `Prisoner` [`.Needs`](obj.Needs) as listed in the scripting section above.

The `Bed` statics will require a [`PrisonerUniform` consumable](PrisonerUniform \(Consumable\)) per day (only if a `Prisoner` entity is likely to be sleeping in it that night), reducing the `Prisoner` `.Needs.Clothing`.

If a prisoner is on "Lockdown" then [`Guard` entities](Guard \(Entity\)) will deliver food to them to reduce their `.Needs.Food`.

If the `Prisoner` is determined to escape, they may start digging an escape `Tunnel` underneath the `Toilet` in their `Cell`. To detect the `Tunnel`, `Guard` entities will need to search the room, and ideally specifically search the `Toilet`, or alternatively a [`Dog`](Dog \(Entity\)) will need to detect it while on [`.Patrol`](obj.Patrol). The exposed `Tunnel` can then be removed using the [`RemoveTunnels` command](RemoveTunnels \(Material\)).

If a cell looks properly enclosed but displays an error about not being enclosed:

* Make sure the cell 'room' covers all tiles in the room (but not under the door)
* Make sure there isn't a tunnel under the cell

##See Also

* [Rooms](Rooms):
  * [`Deliveries`](Deliveries \(Room\)) - new `PrisonerUniform` consumables delivered here
  * [`Laundry`](Laundry \(Room\)) - existing `PrisonerUniform` consumables come from here
  * [`Solitary`](Solitary \(Room\))
  * [`SuperiorCell`](SuperiorCell \(Room\))
* Other Sites:
  * [DevWiki](http://devwiki.introversion.co.uk/pa/index.php/Cell)
  * [Prison Architect Wikia](http://prison-architect.wikia.com/wiki/Cell)
    * [Cell Quality](http://prison-architect.wikia.com/wiki/Cell_Quality)