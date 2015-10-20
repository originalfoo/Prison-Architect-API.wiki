> Were you looking for...?
> * ...things on the "Objects" menu? _See [Statics](Statics) and [Doors](Doors)._
> * ...things on the "Utilities" menu? _See [Utilities](Utilities) and [Wireables](Wireables)._
> * ...things on the "Staff" menu? _See [Entities](Entities)._
> * ...room requirements? _See [`Object`](Object), [`AdjacentObject`](AdjacentObject) and [`LikelyObject`](LikelyObject)._
> * ...scripting global `Object`? _See [Object (Global)](Object \(Global\))._
>
> _Confusing, huh? Just you wait..._

## Overview

From an _end-user perspective_, Objects are things that appear on the "Objects" menu. However, from a _modding perspective_ Objects define a vast range of additional things that appear on the map.

To try and avoid confusion, the wiki splits Objects in to several categories as shown in the sidebar (along with the [`Properties`](Properties) used to put stuff in that category, where applicable).

##Modding

Objects are highly moddable...

###Menus

Objects appear in different menus (or no menus) depending on the settings used in their definition blocks within `materials.txt`. For detailed information, choose your menu from the list below:

* [Staff menu](Entities)
* [Objects menu](Statics)
* [Utilities menu](Utilities)

Stuff on other menus is defined elsewhere, see [Menus](Menus) for details.

###Menu Icons

Regardless of which of the three menus an object appears in, its menu icon can be defined in one of the following two ways:

* [`ToolbarSprite`](ToolbarSprite)
* Or the first defined `Sprite`...

###Sprites

The `Sprite` of an object defines what it looks like on the map. There are two approaches to defining sprites (keep reading before choosing one):

* [`Sprite` (using `objects.png`)](Sprite)
* [`Sprite` (using `sprites.png`)](Sprite \(sprites.png\))

If you're using a sprite that's _already part of the base game_, use the first approach (`objects.png`). All you'll need to do is refer to the existing sprite by its name.

If you want to use a _custom sprite_, use the second approach (`sprites.png`). There's even an [online sprite editor](Chad's Sprite Editor) you can use.

You can define multiple sprites for an object, and use either the [`SpriteVariants` setting](SpriteVariants) to choose one at random when the object is placed on the map, or use [`.SubType` scripting](obj.SubType) to have precise control over which sprite is used.

###`Object` Definitions

Add or replace objects (regardless of category) using `BEGIN Object...` definition blocks within [`data/`](data)[`materials.txt`](materials.txt)

A list of known settings is shown below. Which ones you can or should use depends on the category (see links in sidebar for more detailed information). Bullet points are just for aesthetics (don't include them in your definition). **Bold settings are mandatory**, the others are optional.

**`BEGIN Object`**

* **[`Name`](Name) `<objectId>`**
* [`AttachToWall`](AttachToWall) `true|false`
* [`AutoOrder`](AutoOrder) [`<consumableId>`](Consumables)
* [`AutoOrderQuantity`](AutoOrderQuantity) `<number>` - required if `AutoOrder` setting used
* [`BlockedBy *`](BlockedBy) [`<groupId>`](group)
* [`ConstructionTime`](ConstructionTime) `<number>`
* [`Equipment`](Equipment) [`<equipmentId>`](Equipments)
* [`Group *`](Group) [`<groupId>`](group)
* [`Height`](Height) `<tiles>`
* [`MadeOf`](MadeOf) `<id>`
* [`MaxStackSize`](MaxStackSize) `<number>` - `-1` = don't stack?
* [`MoveSpeedFactor`](MoveSpeedFactor) `<number>`
* [`NumSlots`](NumSlots) `<number>` - must also define markers (see `Sprite` settings)
* [`Price`](Price) `<number>`
* [`Properties *`](Properties) `<id>`
* [`RenderDepth`](RenderDepth) `<number>`
* [`RenderPostOffset`](RenderPostOffset) `<number>`
* [`RenderPreOffset`](RenderPreOffset) `<number>`
* [`Research`](Research) [`<researchId>`](Name \(research.txt\))
* [`Sprite`](Sprite) [`<spriteId>`](objects.spritebank) - using [`objects.png`](objects.png)
* [`Sprite ... *`](Sprite \(sprites.png\)) - using [`sprites.png`](sprites.png)
  * `x <offset> y <offset>`
  * `w <offset> h <offset>`
  * [`RotateType`](RotateType) `<mode>`
  * [`Marker ... *`](Marker)
* [`SpriteScale`](SpriteScale) `<number>`
* [`SpriteVariants`](SpriteVariants) `<number>`
* [`StackSprite`](StackSprite) `<spriteId>`
* [`Teleportable`](Teleportable) `true|false`
* [`ToolbarSprite`](ToolbarSprite) [`<spriteId>`](objects.spritebank)
* [`Toughness`](Toughness) `<number>`
* [`ViewRange`](ViewRange) `<number>`
* [`Width`](Width) `<tiles>`
* [`Workers ...`](Workers) - only for [`Processor`](Processor) objects
  * [`Worker *`](Worker) [`<entityId>`](Entities)
* [`Workgroup`](Workgroup) `<id>`

**`END`**

###Scripting

All objects, regardless of category, can be scripted using [`data/`](data)[`scripts/`](scripts)

todo: grants.lua

todo: campaign scripting

##Notes

To make an object appear on the "Objects" menu, define the following settings in it's `materials.txt` definition block:

* [`Name`](Name) `<objectId>`
* [`Price`](Price) - `0` or above
* [`ConstructionTime`](ConstructionTime) - `0` or above

> Note: Adding [`Properties`](Properties) [`RoomSpecific`](RoomSpecific) will auto-hide the object on the "Objects" menu until the applicable room is visible near the centre of the map (applicable rooms define the object as `RequireObject` or `LikelyObject`). If there are no applicable rooms, the user will only be able to see it when they click the `+` button in the bottom-right corner of the menu to unhide all objects.

To move the object to the "Utilities" menu you'll need to add at least one of the following settings:

* [`Group`](Group) [`UtilityStation`](Group#utilitystation)
* [`Properties`](Properties) [`Utility`](Utility) (not checked)
* [`Properties`](Properties) [`Wired`](Wired)

To move the object to the "Staff" menu you'll need to add the following setting:

* [`Properties`](Properties) [`Entity`](Entity)

##See Also