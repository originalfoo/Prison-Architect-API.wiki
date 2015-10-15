##Overview

[![Materials](./ui/toolbar/Materials.png)](Materials) ![Foundations](./ui/menus/materials/Gravel.png)

The `Gravel` material is an outdoor terrain with slow movement speed. 

##[`data/`](data)[`materials.txt`](materials.txt)

`BEGIN Material`

* [`Name`](Name) `Gravel`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`MoveCost`](MoveCost) `0.70000`
* [`SoftEdged`](SoftEdged) `1`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`ObjectRequired`](ObjectRequired) `Concrete`
* [`SpriteType`](SpriteType) `RandomArea`
* [`SpriteOverlayScale`](SpriteOverlayScale) `3`
* [`NumSprites`](NumSprites) `2`
* `BEGIN` [`Sprite0`](SpriteN) `x 20` `y 4` `END`
* `BEGIN` [`Sprite1`](SpriteN) `x 5` `y 2` `END`

`END`

##[`data/`](data)[`scripts/`](scripts)

See [`Object.GetMaterial()`](Object.GetMaterial\(\)).

##Notes

.

##See Also

* [`FancyTiles` (Material)](FancyTiles \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))