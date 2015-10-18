##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms) ![HoldingCell](./ui/menus/rooms/HoldingCell.png)

The `HoldingCell` room provides temporary accommodation for prisoners who don't yet have their own cell. 

##Modding

See [Rooms - Modding](Rooms#modding) for details on how to change menu, icon, sprites and settings.

For referenece here is the definition of this Room:

`BEGIN Room`

* [`Name`](Name) `HoldingCell`
* [`Capturable`](Capturable) `true`
* `BEGIN` [`Requirement`](Requirement) `Type` [`MinimumSize`](MinimumSize) `x 5` `y 5` `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Enclosed`](Enclosed) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Indoor`](Indoor) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`Toilet`](Toilet \(Object\)) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`Bench`](Bench \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`ShowerHead`](ShowerHead \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`Drain`](Drain \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`PhoneBooth`](PhoneBooth \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`Bed`](Bed \(Object\)) `END`

`END`

###Scripting

It's not currently possible to script the actual rooms themselves.

**[`data/`](data)[`scripts/`](scripts)**

* [`.AssignedRoom`](obj.AssignedRoom)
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
  * `.Freedom`
  * `.Hygiene`
  * `.Privacy`
  * `.Sleep`
* [`.RequiredCellType`](obj.RequiredCellType)
* [`.Shackled`](obj.Shackled)
* [`.TimeOfLastMisconduct`](obj.TimeOfLastMisconduct)

##Notes

[`Prisoner` entities](Prisoner \(Entity\)) are brought to the `HoldingCell` whenever there isn't an available cell for them to live in (see [`.FailedToFindCell`](obj.FailedToFindCell) for more info). Most commonly, this is occurs for new intakes who have just come from the [`Intake` room](Intake \(Room\)).

The primary disadvantage of a `HoldingCell` is that it increases, rather than decreases, the [`.Needs.Privacy`](obj.Needs) of the prisoner. Apart from that downside, if you provide a `Bed` and other items usually found in a well-equipped [`Cell` room](Cell \(Room\)) then the holding cell is perfectly good shared accommodation.

If `Bed` statics are placed in the `HoldingCell` then each bed will require a [`PrisonerUniform` consumable](PrisonerUniform \(Consumable\)) per day (only if a `Prisoner` entity is likely to be sleeping in it that night).

While `Shower` objects can be put in a holding cell, it wastes valuable accommodation space. Assuming you have a "Shower" regime slot, it's best to create a dedicated [`Shower` room](Shower \(Room\)) next to the `HoldingCell`, allowing you to cram more prisoners in to the `HoldingCell` as a result.

##See Also

* [Rooms](Rooms):
  * [`Deliveries`](Deliveries \(Room\)) - new `PrisonerUniform` consumables delivered here
  * [`Laundry`](Laundry \(Room\)) - existing `PrisonerUniform` consumables come from here
  * [`Solitary`](Solitary \(Room\))
  * [`SuperiorCell`](SuperiorCell \(Room\))