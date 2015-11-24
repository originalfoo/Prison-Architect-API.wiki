##Overview

[![Rooms](./ui/toolbar/Rooms.png)](Rooms) ![Canteen](./ui/menus/rooms/Canteen.png)

The `Canteen` room ... 

##Modding

See [Rooms - Modding](Rooms#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Room:

`BEGIN Room`

* [`Name`](Name) `Canteen`
* [`Properties`](Properties) [`RequiresSector`](RequiresSector)
* [`Properties`](Properties) [`DiningArea`](DiningArea)
* `BEGIN` [`Requirement`](Requirement) `Type` [`Indoor`](Indoor) `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` `ServingTable` `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` `Table` `END`
* `BEGIN` [`Requirement`](Requirement) `Type` [`Object`](Object) `Id` `Bench` `END`
* `BEGIN` [`LikelyObject`](LikelyObject) `Id` `Bin` `END`

`END`

###Scripting

It's not currently possible to script the actual rooms themselves.

**[`data/`](data)[`scripts/`](scripts)**

* [`.AssignedRoom`](obj.AssignedRoom)
* [`.Walls`](obj.Walls)

##Notes

...

##See Also

* [`` (Room)]( \(Room\))