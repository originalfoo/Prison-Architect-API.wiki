> To avoid confusion with terrain, floor and building materials (this page), we refer to [`Properties`](Properties) [`Material`](Material) _objects_ as [Consumables](Consumables)

##Overview

![Foundations](./ui/toolbar/Foundations.png) ![Materials](./ui/toolbar/Materials.png)

Materials are used for terrain textures, floors, walls and building foundations. There are a few special ones for fire damage (which are themselves non-flammable) and several non-placeable ones that are mostly used in campaign scenarios.

##[`data/`](data)[`materials.txt`](materials.txt)

The following list includes all known settings applicable to Materials. Bullet points are just for aesthetics (don't include them in your definition). **Bold settings are mandatory**, all other settings are optional.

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

##[`data/`](data)[`scripts/`](scripts)

**Materials themselves can't currently be scripted**; however [Objects](Objects) can and they have some limited features for detecting (but not altering or spawning) materials.

* [`Object.GetMaterial()`](Object.GetMaterial\(\)) returns the `<materialId>` for a given `x,y` co-ordinate on the map.
* [`.Walls`](obj.Walls) gives some idea of whether there are walls adjacent to a specific map tile (although it doesn't handle walls on opposite sides very well)

While very limited, these features have facilitated things like gardening/vegetable mods that only allow growing plants on soil (dirt, grass, etc) and other mods to make 'wandering' entities which are constrained by walls.

The "Commands" materials generally relate to user interactions on the "Foundations" and "Materials" menu. It's not clear if scripts can use them in any way (as they are defined as materials, not objects).

##Notes

To get a material on the "Materials" menu, it needs to define at least the following settings:

* [`Name`](Name) `<materialId>`
* [`ConstructionTime`](ConstructionTime) `<number>`
* [`Price`](Price) `<number>`

There doesn't seem to be any way to move materials in to the "Foundations" menu, it seems that menu is completely hard-coded in the game.

Any material with the `BlockMovement` `true` setting (or maybe just having `Wall` appear in it's `<materialId>`?) is added to [`Group`](Group) [`Wall`](Group) and can subsequently be used to block object placement via an objects' [`BlockedBy`](BlockedBy) setting.

The non-placeable materials listed in the sidebar are mostly used in the campaign. There are numerous mods available to make them available in normal prisons.

The fire damage materials are automatically placed by the game in areas that have suffered fire damage, replacing walls and ground affected by the fire.

The `Water` material, which is used for *lakes*, seems to be hard-coded to prevent tunnelling.

##See Also

* [`Properties`](Properties) [`Material`](Material) aka [Consumables](Consumables)
* [`Group`](Group) [`Wall`](Group)
* [`BlockedBy`](BlockedBy) `Wall`
* [`Object.GetMaterial()`](Object.GetMaterial\(\))
* [`.Walls`](obj.Walls)