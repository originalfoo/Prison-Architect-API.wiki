##Overview

[![Roof](./ui/toolbar/Materials.png)](Materials) ![Roof](./ui/menus/materials/Roof.png)

The `Roof` material is possibly only used in campaign maps to depict roofs on buildings.

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `Roof`
* [`ConstructionTime`](ConstructionTime) `-1.00000` - removes it from menus
* [`SpriteType`](SpriteType) `Connected`
* [`NumSprites`](NumSprites) `1`
* `BEGIN` [`Sprite0`](SpriteN) `x 15` `y 12` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

##Notes

Removed from menus so can't be placed in-game.

![RoofTileset](./ui/menus/materials/RoofTileset.png)

The design is that of a concrete roof (very plain) but there are also several adornment tiles for depicting air conditioning, stairwell, vents, etc.

Due to the way it's tileset is defined, the `Roof` material itself could be made to act like walls (if given `BlockMovement` property) and the adornments could also be made blocking (with `Properties` `BlockMovement`) - this could make for an interesting structure for use in prisons or campaigns.

To fill the `Roof` "walls" the most suitable material seems to be `ConcreteTiles`.

##See Also

* [`ConcreteTiles` (Material)](ConcreteTiles \(Material\))
