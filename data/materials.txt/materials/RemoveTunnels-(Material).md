##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![RemoveTunnels](./ui/menus/materials/RemoveTunnels.png)

The `RemoveTunnels` material appears on the "Materials" menu and is used by the player as a tool to remove tunnels.

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `RemoveTunnels`
* [`ConstructionTime`](ConstructionTime) `5.00000`
* [`SoftEdged`](SoftEdged) `-1`
* [`Price`](Price) `-20`
* `BEGIN` [`Sprite0`](SpriteN) `x 13` `y 3` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

Doesn't seem to be scriptable in any way.

##Notes

This tool can only be used once tunnels have been exposed (ideally by a [`Dog`](Dog \(Entity\)) or searching toilets in cells while the tunnel is still being made, otherwise by a tunnel exit).

When placed on exposed tunnel materials, the material acts as a job marker for [`Workman` entities](Workman \(Entity\)). Once the job is complete, any tunnel material on the same tile will be removed.

The Tunnels themselves don't appear in any of the settings files and must therefore be completely hard-coded in to the game. The sprites used for Tunnels can be found in the bottom-left corner of [`tileset.png`](tileset.png).

On the subject of Tunnels, the `MoveCost` setting of materials seems to affect the speed at which they are created by prisoners, most notably used on [`PerimeterWall` material](PerimeterWall \(Material\)) which has an incredibly slow `MoveCost` `0.1`.

##See Also

* [`CancelJobs` (Material)](CancelJobs \(Material\))
* [`MoveCost`](MoveCost) - affects tunnelling speed
* [`PerimeterWall` (Material)](PerimeterWall \(Material\)) - difficult to tunnel under
* [`Water` (Material)](Water \(Material\)) - difficult to tunnel under