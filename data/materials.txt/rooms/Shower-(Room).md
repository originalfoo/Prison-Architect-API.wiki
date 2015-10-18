##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms) ![Shower](./ui/menus/rooms/Shower.png)

The `Shower` room caters to the "Hygiene" need of `Prisoner` entities.

##Modding

See [Rooms - Modding](Rooms#modding) for details on how to change menu, icon, sprites and settings.

For referenece here is the definition of this Room:

`BEGIN Room`

* [`Name`](Name) `Shower`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` [`ShowerHead`](ShowerHead \(Object\)) `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` [`Drain`](Drain \(Object\)) `END`
`END`

`END`

###Scripting

It's not currently possible to script the actual rooms themselves.

**[`data/`](data)[`scripts/`](scripts)**

* [`.Naked`](obj.Naked)
* [`.Needs.Hygiene`](obj.Needs)

##Notes

The "Hygiene" need is primarily increased by sleeping, so `Shower` rooms should be placed close to accommodation rooms.

##See Also

* [Rooms](Rooms):
  * [`HoldingCell`](HoldingCell \(Room\))
* [Consumables](Consumables):
  * [`LargePipe`](LargePipe \(Consumable\))
  * [`SmallPipe`](SmallPipe \(Consumable\))
* [Materials](Materials):
  * [`CeramicFloor`](CeramicFloor \(Material\))
  * [`WhiteTiles`](WhiteTiles \(Material\))