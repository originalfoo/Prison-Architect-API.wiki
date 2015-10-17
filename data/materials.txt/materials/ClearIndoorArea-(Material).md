##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![ClearIndoorArea](./ui/menus/Bulldozer.png)

The `ClearIndoorArea` material is a command that removes all [Equipment](Equipment), [Materials](Materials) and most [Objects](Objects) from an area within a building, leaving behind just the floor, walls and [Entities](Entities).

> need to double check that overview is technically correct

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `ClearIndoorArea`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 3` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

Doesn't seem to be scriptable in any way.

##Notes

The command is accessed from the "Materials" menu and then the player drags across the area they want to clear. Several [`Workman` (Entity)](Workmen \(Entity\)) will then come and dump the contents of that area.

This process causes a great deal of [`Garbage` (Garbage)](Garbage \(Garbage\)) that can keep workers busy for quite some time if there isn't a nearby [`Garbage` (Room)](Garbage \(Room\)) site or [`Bin` (Garbage)](Bin \(Garbage\)).

##See Also

* [`CancelJobs` (Material)](CancelJobs \(Material\))
* [`Demolish` (Material)](Demolish \(Material\))
* [`DemolishWalls` (Material)](DemolishWalls \(Material\))
* [`RemoveTunnels` (Material)](RemoveTunnels \(Material\))