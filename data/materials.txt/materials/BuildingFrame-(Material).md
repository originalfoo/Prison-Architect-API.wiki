##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials)

The `BuildingFrame` material is used as an automatic intermediary step between placing building foundations (`Building` and `BuildingConcrete`) and the fully constructed building (`ConcreteFloor`, `BrickWall` or `ConcreteWall`, and `Light` placement if enabled).

##Modding

The following modding options are available...

###Menus

See [Materials - Menus](Materials#menus)

###`Material` Definition

The settings of this material can be [changed](Materials#material-definitions) in [`data/`](data)[`materials.txt`](materials.txt)

For reference, here are the default settings it uses:

`BEGIN Material`

* [`Name`](Name) `BuildingFrame`
* [`ConstructionTime`](ConstructionTime) `1.00000`
* [`MoveCost`](MoveCost) `0.800000`
* [`SoftEdged`](SoftEdged) `-1`
* [`BlockVisibility`](BlockVisibility) `true`
* [`ObjectRequired`](ObjectRequired) `Steel`
* [`IndoorOutdoor`](IndoorOutdoor) `1`
* [`SpriteType`](SpriteType) `Connected`
* [`NumSprites`](NumSprites) `1`
* `BEGIN` [`Sprite0`](SpriteN) `x 0` `y 12` `END`

`END`

###Scripting

See [Materials - Scripting](Materials#scripting)

See [`Object.GetMaterial()`](Object.GetMaterial\(\))

##Notes

Sequence is: Place foundations > Build frame > Finish construction (floor, walls and lights)

The `BuildingFrame` is constructed from the edges of the building due to the `BlockMovement` setting on the foundations. Neat trick.

If there isn't a [door](Doors) or other gap in the walls, the building construction won't complete; in this scenario the `BuildingFrame` will remain indefinitely until a door is placed.

##See Also

* [`Building` (Material)](Building \(Material\)) - foundations
* [`BuildingConcrete` (Material)](BuildingConcrete \(Material\)) - foundations
* [`ConcreteFloor` (Material)](ConcreteFloor \(Material\))
* [`BrickWall` (Material)](BrickWall \(Material\))
* [`ConcreteWall` (Material)](ConcreteWall \(Material\))
* [`Steel` (Consumable)](Steel \(Consumable\))
* `Light` (Object)