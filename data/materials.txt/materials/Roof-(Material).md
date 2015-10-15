##Overview

[![Roof](./ui/toolbar/Materials.png)](Materials) ![Roof](./ui/menus/materials/Roof.png)

The `Roof` material is possibly only used in campaign maps to depict roofs on buildings.

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

The settings of this material can be [changed](Materials). For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `Roof`
* [`ConstructionTime`](ConstructionTime) `-1.00000` - removes it from menus
* [`SpriteType`](SpriteType) `Connected`
* [`NumSprites`](NumSprites) `1`
* `BEGIN` [`Sprite0`](SpriteN) `x 15` `y 12` `END`

`END`

###[`data/`](data)[`scripts/`](scripts)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)).

##Notes

Removed from menus so can't be placed in-game.

![RoofTileset](./ui/menus/materials/RoofTileset.png)

The design is that of a concrete roof (very plain) but there are also several adornment tiles for depicting air conditioning, stairwell, vents, etc.

##See Also

* [`` (Material)]( \(Material\))
