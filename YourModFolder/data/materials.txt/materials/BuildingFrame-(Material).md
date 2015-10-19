##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials)  ![BuildingFrame](./ui/menus/materials/BuildingFrame.png)

The `BuildingFrame` material is used as an automatic intermediary step between placing building foundations (`Building` and `BuildingConcrete`) and the fully constructed building (`ConcreteFloor`, `BrickWall` or `ConcreteWall`, and `Light` placement if enabled).

##Modding

See [Materials - Modding](Materials#modding) for scripting information and details on how to change menu, icons, sprites, and settings.

For reference, here is the default definition for this material:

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

See [`Object.GetMaterial()`](Object.GetMaterial\(\))

##Notes

Sequence is: Place foundations > Build frame > Finish construction (floor, walls and lights)

The `BuildingFrame` is constructed from the edges of the building due to the `BlockMovement` setting on the foundations. Neat trick.

If there isn't a [door](Doors) or other gap in the walls, the building construction won't complete; in this scenario the `BuildingFrame` will remain indefinitely until a door is placed.

##See Also

* [Materials](Materials):
  * [`Building`](Building \(Material\)) - foundations
  * [`BuildingConcrete`](BuildingConcrete \(Material\)) - foundations
  * [`ConcreteFloor`](ConcreteFloor \(Material\))
  * [`BrickWall`](BrickWall \(Material\))
  * [`ConcreteWall`](ConcreteWall \(Material\))
* [Consumables](Consumables):
  * [`Steel`](Steel \(Consumable\))
* [Objects](Objects):
  * `Light`