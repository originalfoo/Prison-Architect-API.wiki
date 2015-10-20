##Overview

![Concrete](./ui/menus/objects/consumables/Concrete.png)

The `Concrete` consumable is used in construction (see [Materials](Materials)).

##Modding

See [Consumables - Modding](Consumables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Consumable:

`BEGIN Object`

* [`Name`](Name) `Concrete`
* [`MaxStackSize`](MaxStackSize) `20`
* [`Teleportable`](Teleportable) `true`
* [`Price`](Price) `-10`
* [`RenderDepth`](RenderDepth) `1`
* [`Sprite`](Sprite) `Concrete`
* [`StackSprite`](StackSprite) `StackConcrete`
* [`Properties`](Properties) [`Material`](Material)

`END`

##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* [`materials.txt`](materials.txt):
  * [`ObjectRequired`](ObjectRequired)
* [Foundations](Materials):
  * [`BuildingConcrete`](BuildingConcrete \Material\))
* [Materials](Materials):
  * [`BurntFloor`](BurntFloor \Material\))
  * [`ConcreteFloor`](ConcreteFloor \Material\))
  * [`ConcreteTiles`](ConcreteTiles \Material\))
  * [`ConcreteWall`](ConcreteWall \Material\))
  * [`FancyTiles`](FancyTiles \Material\))
  * [`Gravel`](Gravel \Material\))
  * [`MarbleTiles`](MarbleTiles \Material\))
  * [`MetalFloor`](MetalFloor \Material\))
  * [`MosaicFloor`](MosaicFloor \Material\))
  * [`PavingStone`](PavingStone \Material\))
  * [`Road`](Road \Material\))
  * [`RoadCrossing`](RoadCrossing \Material\))
  * [`RoadCrossingLeft`](RoadCrossingLeft \Material\))
  * [`RoadCrossingRight`](RoadCrossingRight \Material\))
  * [`RoadMarkings`](RoadMarkings \Material\))
  * [`RoadMarkingsLeft`](RoadMarkingsLeft \Material\))
  * [`RoadMarkingsRight`](RoadMarkingsRight \Material\))
  * [`Stone`](Stone \Material\))
  * [`WhiteTiles`](WhiteTiles \Material\))