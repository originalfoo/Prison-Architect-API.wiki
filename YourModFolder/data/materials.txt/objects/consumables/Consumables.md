> To avoid confusion with actual [_Materials_](Materials) (terrain, floor and building materials, etc.), we refer to _Objects_ that use [`Properties`](Properties) [`Material`](Material) as "[Consumables](Consumables)" throughout the entirety of this wiki.

##Overview

##Modding

The following modding options are available...

###Menus & Menu Icons

Consumables generally don't appear on any menu; however as the `Utility` consumables (see sidebar) illustrate, it's possible to put consumables on a menu (most likely the [Objects](Objects) or [Utilities](Utilities) menus).

For more details on the required settings for various menus, see [Menus](Menus). 

###Sprites

The `Sprite` of a consumable defines what it looks like on the map. There are two approaches to defining sprites (keep reading before choosing one):

* [`Sprite` (using `objects.png`)](Sprite)
* [`Sprite` (using `sprites.png`)](Sprite \(sprites.png\))

If you're using a sprite that's _already part of the base game_, use the first approach (`objects.png`). All you'll need to do is refer to the existing sprite by its name.

_Note: Many consumable sprites, especially the stack sprites, spill over in to `people.png`, which is silently merged with `objects.png` when the game loads. For more information on that weirdness, see [`objects.spritebank`](objects.spritebank)._

If you want to use a _custom sprite_, use the second approach (`sprites.png`). There's even an [online sprite editor](Chad's Sprite Editor) you can use.

###Consumable Definitions

Add or replace consumables using `BEGIN Object...` definition blocks within [`data/`](data)[`materials.txt`](materials.txt), and make sure to add the `Properties` `Material` setting to denote that the object is a consumable.

A list of known settings is shown below. Bullet points are just for aesthetics (don't include them in your definition). **Bold settings are mandatory**, the others are optional.

**`BEGIN Object`**

* **[`Name`](Name) `<consumableId>`**
* [`MadeOf`](MadeOf) `<id>`
* [`MaxStackSize`](MaxStackSize) `<number>` - must also define `StackSprite` setting (see below)
* [`MoveSpeedFactor`](MoveSpeedFactor) `<number>`
* [`Price`](Price) `<number>`
* **[`Properties`](Properties) [`Material`](Material)** - required to identify object as a consumable
* [`Properties`](Properties) [`Sellable`](Sellable)
* [`Properties`](Properties) [`SlowDelivery`](SlowDelivery)
* [`RenderDepth`](RenderDepth) `1`
* [`Sprite`](Sprite) [`<spriteId>`](objects.spritebank) - using [`objects.png`](objects.png)
* [`Sprite ... *`](Sprite \(sprites.png\)) - using [`sprites.png`](sprites.png)
  * `x <offset> y <offset>`
  * `w <offset> h <offset>`
  * [`RotateType`](RotateType) `<mode>`
  * [`Marker ... *`](Marker)
* [`SpriteScale`](SpriteScale) `<number>`
* [`StackSprite`](StackSprite) [`<spriteId>`](objects.spritebank) - required if you defined `MaxStackSize`
* [`Teleportable`](Teleportable) `true|false`
* [`Toughness`](Toughness) `<number>`

**`END`**

#####Utility consumables

There is a special collection of consumables relating to [Utilities](Utilities). Uniquely, this collection appears on the `Utilities` menu and can be placed in-game by the player, and as a result these specific consumables have a bunch of extra settings:

* [`BlockedBy`](BlockedBy) `LargePipe` - only for `SmallPipe` consumable
* [`BlockedBy`](BlockedBy) `UtilityStation`
* [`ConstructionTime`](ConstructionTime) `1.00000` - required for menu inclusion
* [`Group`](Group) [`LargePipe`](Group) - only for `LargePipe` consumable
* [`Group`](Group) [`SmallPipe`](Group) - only for `SmallPipe` consumable
* [`Price`](Price) `<number>` - required for menu inclusion
* [`Properties`](Properties) [`Utility`](Utility) - required for menu inclusion
* [`Properties`](Properties) [`CanPlaceOnRoad`](CanPlaceOnRoad)
* [`RenderDepth`](RenderDepth) `1` (for pipes) or `2` (for `ElectricalCable`)

###Scripting

While all consumables can be scripted using [`data/`](data)[`scripts/`](scripts), it's generally best to avoid scripting the consumables themselves due to the vast quantities of them that can appear on the map (which would grind the game to a halt with all those events being triggered every frame).

Instead, script some other object and have that centrally iterate the consumable as applicable.

todo: grants.lua

todo: campaign scripting

##Notes

##See Also

* 