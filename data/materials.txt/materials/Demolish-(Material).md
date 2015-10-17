##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials) ![Demolish](./ui/menus/Bulldozer.png)

The `Demolish` material is a command on the "Foundations" menu that demolishes everything within a specified area, leaving just terrain and some pipes/cables behind.

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

`BEGIN Material`

* [`Name`](Name) `Demolish`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 3` `END`

`END`

Doesn't seem to be scriptable in any way.

##Notes

The command is accessed from the "Foundations" menu and then the player drags across the area they want to demolish. Several [`Workman` (Entity)](Workmen \(Entity\)) will then come and dump pretty much everything in that area. It's like reverse-ecocide.

This process causes a great deal of [`Garbage` (Garbage)](Garbage \(Garbage\)) that can keep workers busy for quite some time if there isn't a nearby [`Garbage` (Room)](Garbage \(Room\)) site.

##See Also

* [`CancelJobs` (Material)](CancelJobs \(Material\))
* [`ClearIndoorArea` (Material)](ClearIndoorArea \(Material\))
* [`DemolishWalls` (Material)](DemolishWalls \(Material\))
* [`RemoveTunnels` (Material)](RemoveTunnels \(Material\))