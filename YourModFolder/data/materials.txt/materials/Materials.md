> _Objects_ that use [`Properties`](Properties) [`Material`](Material) are referred to as "[Consumables](Consumables)" throughout the entirety of this wiki to avoid confusion with the real _Materials_ discussed below (terrain, floor and building materials, etc.).

##Overview

![Foundations](./ui/toolbar/Foundations.png) ![Materials](./ui/toolbar/Materials.png)

Materials define foundations, terrain, floors, walls and a few other things.

A list of all foundations and materials from the base game can be found in the sidebar.

[![Building](./ui/menus/materials/Building.png)](Building \(Material\)) 
[![BuildingConcrete](./ui/menus/materials/BuildingConcrete.png)](BuildingConcrete \(Material\)) 
[![BuildingFrame](./ui/menus/materials/BuildingFrame.png)](BuildingFrame \(Material\)) 
[![BurntFloor](./ui/menus/materials/BurntFloor.png)](BurntFloor \(Material\)) 
[![BurntWall](./ui/menus/materials/BurntWall.png)](BurntWall \(Material\)) 
[![BrickWall](./ui/menus/materials/BrickWall.png)](BrickWall \(Material\)) 
[![ConcreteWall](./ui/menus/materials/ConcreteWall.png)](ConcreteWall \(Material\)) 
[![Fence](./ui/menus/materials/Fence.png)](Fence \(Material\)) 
[![PerimeterWall](./ui/menus/materials/PerimeterWall.png)](PerimeterWall \(Material\)) 
[![Roof](./ui/menus/materials/Roof.png)](Roof \(Material\)) 
[![CeramicFloor](./ui/menus/materials/CeramicFloor.png)](CeramicFloor \(Material\)) 
[![ConcreteFloor](./ui/menus/materials/ConcreteFloor.png)](ConcreteFloor \(Material\)) 
[![FancyTiles](./ui/menus/materials/FancyTiles.png)](FancyTiles \(Material\)) 
[![MarbleTiles](./ui/menus/materials/MarbleTiles.png)](MarbleTiles \(Material\)) 
[![MetalFloor](./ui/menus/materials/MetalFloor.png)](MetalFloor \(Material\)) 
[![MosaicFloor](./ui/menus/materials/MosaicFloor.png)](MosaicFloor \(Material\)) 
[![WhiteTiles](./ui/menus/materials/WhiteTiles.png)](WhiteTiles \(Material\)) 
[![WoodenFloor](./ui/menus/materials/WoodenFloor.png)](WoodenFloor \(Material\)) 
[![ConcreteTiles](./ui/menus/materials/ConcreteTiles.png)](ConcreteTiles \(Material\)) 
[![Gravel](./ui/menus/materials/Gravel.png)](Gravel \(Material\)) 
[![PavingStone](./ui/menus/materials/PavingStone.png)](PavingStone \(Material\)) 
[![Stone](./ui/menus/materials/Stone.png)](Stone \(Material\)) 
[![Dirt](./ui/menus/materials/Dirt.png)](Dirt \(Material\)) 
[![Grass](./ui/menus/materials/Grass.png)](Grass \(Material\)) 
[![LongGrass](./ui/menus/materials/LongGrass.png)](LongGrass \(Material\)) 
[![Mud](./ui/menus/materials/Mud.png)](Mud \(Material\)) 
[![Sand](./ui/menus/materials/Sand.png)](Sand \(Material\)) 
[![Water](./ui/menus/materials/Water.png)](Water \(Material\)) 
[![Road](./ui/menus/materials/Road.png)](Road \(Material\)) 
[![RoadCrossing](./ui/menus/materials/RoadCrossing.png)](RoadCrossing \(Material\)) 
[![RoadMarkings](./ui/menus/materials/RoadMarkingsEdge.png)](RoadMarkings \(Material\)) 

##Modding

The following modding options are available...

###Menus

_It is not currently possible to add materials to the "Foundations" menu (it's hard-coded in the base game)._

To add a material to the "Materials" menu, ensure it has the following settings in its definition block (see later):

* [`Name`](Name) `<materialId>`
* [`ConstructionTime`](ConstructionTime) `<number>` - must be `0` or above (`-1` hides from menu)

Stuff on other menus is defined elsewhere, see [Menus](Menus) for details.

**Menu Icons**

To add or update icons in the "Foundations" or "Materials" menus, use [`data/`](data)[`tileset.png`](tileset.png)

Note: You can view the base game's [tileset.png](https://github.com/aubergine10/Prison-Architect-API/blob/master/main/data/tileset.png) for reference.

The icon is set by the [`Sprite0`](SpriteN) setting in the materials' definition block.

_It is not currently possible to use `sprites.png` for the icons._

###Sprites

Sprites define how the foundation or material will look when it is placed on the map.

To add or update foundation or material sprites, use [`data/`](data)[`tileset.png`](tileset.png)

Note: You can view the base game's [tileset.png](https://github.com/aubergine10/Prison-Architect-API/blob/master/main/data/tileset.png) for reference.

See [`SpriteType`](SpriteType) for details about how the sprites must be arranged and defined.

###`Material` Definitions

Add or replace materials using `BEGIN Material...` definition blocks within [`data/`](data)[`materials.txt`](materials.txt)

Note: You can replace foundation definitions the same way, but you can't add new foundations.

A list of known settings is shown below (bullet points are just for aesthetics don't include them in your definition). **Bold settings are mandatory**.

**`BEGIN Material`**

* **[`Name`](Name) `<materialId>`**
* [`BlockMovement`](BlockMovement) `true|false`
* [`BlockVisibility`](BlockVisibility) `true|false`
* [`ConstructionTime`](ConstructionTime) `<number>`
* [`IndoorOutdoor`](IndoorOutdoor) `<mode>`
* [`MoveCost`](MoveCost) `<number>`
* [`NumSprites`](NumSprites) `<number>`
* [`ObjectRequired`](ObjectRequired) `<consumableId>`
* [`Price`](Price) `<number>`
* [`SoftEdged`](SoftEdged) `<mode>`
* **[`Sprite0..N ... *`](SpriteN)** - at least one block
  * **`x <x> y <y>`**
* [`SpriteType`](SpriteType) `<mode>`
* [`SpriteOverlayScale`](SpriteOverlayScale) `<number>`

**`END`**

###Scripting

It's not currently possible to script the actual foundations or materials themselves.

**[`data/`](data)[`scripts/`](scripts)**

* Find adjacent walls using [`.Walls`](obj.Walls)
* Determine the foundation or material at any given map location using [`Object.GetMaterial()`](Object.GetMaterial\(\))
* [Entities](Entities) respect the `BlockMovement` setting
* [Vehicles](Vehicles) seem to ignore the `BlockMovement` setting

**todo: grants.lua**

**todo: campaign scripting**

##Notes

Any material with the `BlockMovement` `true` setting (or maybe just having `Wall` appear in it's `<materialId>`?) is added to [`Group`](Group) [`Wall`](Group) and can subsequently be used to block [Object](Objects) placement via its [`BlockedBy`](BlockedBy) setting.

The fire damage materials are automatically placed by the game in areas that have suffered fire damage, replacing walls and ground affected by the [`Fire` (Special Effect)](Fire \(Special Effect\)).

The non-placeable materials listed in the sidebar are mostly used in the campaign. There are numerous mods available to make them available in normal prisons.

The total cost of placing a material is the material cost plus the cost of the `RequiredObject`. For example, `PerimeterWall` costs $200 per tile ($150 for `PerimeterWall`, $50 for its `RequiredObject` of `Brick`).

##See Also

* [`materials.txt`](materials.txt):
  * [`Properties`](Properties) [`Material`](Material) aka [Consumables](Consumables)
  * [`Group`](Group) [`Wall`](Group)
  * [`BlockedBy`](BlockedBy) `Wall`
* [`data/`](data)[`scripts/`](scripts):
  * [`Object.GetMaterial()`](Object.GetMaterial\(\))
  * [`.Walls`](obj.Walls)