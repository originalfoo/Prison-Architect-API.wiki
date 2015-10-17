> _Objects_ that use [`Properties`](Properties) [`Material`](Material) are referred to as "[Consumables](Consumables)" throughout the entirety of this wiki to avoid confusion with the real _Materials_ discussed below (terrain, floor and building materials, etc.).

##Overview

![Foundations](./ui/toolbar/Foundations.png) ![Materials](./ui/toolbar/Materials.png)

Materials are used for terrain textures, floors, walls and building foundations, and a few other things.

A list of all foundations and materials from the base game can be found in the sidebar. 

##Modding

The following modding options are available...

###Menus

_It is not currently possible to add materials to the "Foundations" menu (it's hard-coded in the base game)._

You can, however, add materials to the "Materials" menu. To do so you will need have at least the following settings in the material's definition block (see later):

* [`Name`](Name) `<materialId>`
* [`ConstructionTime`](ConstructionTime) `<number>` - must be `0` or above (`-1` hides from menu)

Stuff on other menus is defined elsewhere, see [Menus](Menus) for details.

####Menu Icons

To add or update icons in the "Foundations" or "Materials" menus, use [`data/`](data)[`tileset.png`](tileset.png)

The menu icon is then defined by the [`Sprite0`](SpriteN) setting in the material's definition block.

_It is not currently possible to use `sprites.png` for the menu icons._

###`Material` Definitions

Add or replace materials using `BEGIN Material...` definition blocks within [`data/`](data)[`materials.txt`](materials.txt)

Note: You can replace foundation definitions the same way, but you can't add new foundations.

The following list includes all known settings applicable to Materials. Bullet points are just for aesthetics (don't include them in your definition). **Bold settings are mandatory**, everything else is optional.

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

####[`data/`](data)[`scripts/`](scripts)

[Object](Objects) [scripts](scripts) can find adjacent walls using [`.Walls`](obj.Walls). They can also determine the type of foundation or material at any given location using the [`Object.GetMaterial()`] function. [Entities](Entities) will respect the `BlockMovement` setting of foundations and materials when moving around the map. [Vehicles](Vehicles), on the other hand, seem to ignore the `BlockedBy` setting.

#### todo: grants.lua ?

#### todo: campaign scripting

##Notes

Any material with the `BlockMovement` `true` setting (or maybe just having `Wall` appear in it's `<materialId>`?) is added to [`Group`](Group) [`Wall`](Group) and can subsequently be used to block [Object](Objects) placement via its [`BlockedBy`](BlockedBy) setting.

The fire damage materials are automatically placed by the game in areas that have suffered fire damage, replacing walls and ground affected by the [`Fire` (Special Effect)](Fire \(Special Effect\)).

The non-placeable materials listed in the sidebar are mostly used in the campaign. There are numerous mods available to make them available in normal prisons.

##See Also

* [`Properties`](Properties) [`Material`](Material) aka [Consumables](Consumables)
* [`Group`](Group) [`Wall`](Group)
* [`BlockedBy`](BlockedBy) `Wall`
* [`Object.GetMaterial()`](Object.GetMaterial\(\))
* [`.Walls`](obj.Walls)