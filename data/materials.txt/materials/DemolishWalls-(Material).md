##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![DemolishWalls](./ui/menus/Bulldozer.png)

The `DemolishWalls` material is a command on the "Materials" menu that lets the player select walls which will then be demolished.

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `DemolishWalls`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 3` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

Doesn't seem to be scriptable.

##Notes

This tool can only be used on tiles that have wall materials (most likely determined by the `BlockMovement` setting on those materials or presence of `Wall` in their `<materialId>`).

The command is accessed from the "Foundations" menu and then the player drag-selects walls they wish to demolish. Several [`Workman` (Entity)](Workmen \(Entity\)) will then come and dump the walls.

This process causes a great deal of [`Garbage` (Garbage)](Garbage \(Garbage\)) that can keep workers busy for quite some time if there isn't a nearby [`Garbage` (Room)](Garbage \(Room\)) site.

The material that remains after demolishing a wall depends on where the wall is:

* Indoor walls leave behind `ConcreteFloor`
* Exterior-facing walls often leave behind `ConcreteTile`
* Outdoor walls often leave behind the terrain material that was there before the wall was built
* The `PavingStone` around `PerimeterWall` is not deleted, and thus leaves behind an ugly slug-trail either side of the wall

##See Also

* [`CancelJobs` (Material)](CancelJobs \(Material\))
* [`ClearIndoorArea` (Material)](ClearIndoorArea \(Material\))
* [`DemolishWalls` (Material)](DemolishWalls \(Material\))
* [`RemoveTunnels` (Material)](RemoveTunnels \(Material\))
* [`BrickWall` (Material)](BrickWall \(Material\))
* [`ConcreteTile` (Material)](ConcreteTile \(Material\))
* [`ConcreteWall` (Material)](ConcreteWall \(Material\))
* [`PerimeterWall` (Material)](PerimeterWall \(Material\))
* [`ConcreteFloor` (Material)](ConcreteFloor \(Material\))
* [`ConcreteTile` (Material)](ConcreteTile \(Material\))
* [`PavingStone` (Material)](PavingStone \(Material\))