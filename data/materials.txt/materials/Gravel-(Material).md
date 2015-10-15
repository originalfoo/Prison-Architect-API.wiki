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

Due to its slow speed, it's a useful terrain to surround your prison with in order to slow down escaping prisoners.

Looks fairly decent next to `Road` material and sometimes around `Grass`. In fact, you could put it between a `Stone` path and the `Grass` to stop people walking on the grass. Genius!

##See Also

* [`Grass` (Material)](Grass \(Material\))
* [`Road` (Material)](Road \(Material\))
* [`Concrete` (Consumable)](Concrete \(Consumable\))