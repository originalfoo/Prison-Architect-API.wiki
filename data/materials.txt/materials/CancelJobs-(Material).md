##Overview

The `CancelJobs` material is used by the player as a tool to remove walls.

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `CancelJobs`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`SoftEdged`](SoftEdged) `-1`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 3` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

Doesn't seem to be scriptable in any way.

##Notes

This tool is placed via right-clicking foundation- or material-related jobs on the map while the relevant menu is open (and in some cases even if the menu is closed).

When placed, it immediately removes the jobs on the same map tile. 

##See Also

* [`ClearIndoorArea`](ClearIndoorArea \(Material\))
* [`Demolish`](Demolish \(Material\))
* [`DemolishWalls`](DemolishWalls \(Material\))
* [`RemoveTunnels`](RemoveTunnels \(Material\))