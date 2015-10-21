##Overview

Wireables are a special category of [Objects](Objects) which can be connected together with data wires, allowing them to send signals to one another.

##Modding

The following modding options are available...

###Menus & Menu Icons

To make something wireable, it requires the `Properties` `Wired` settting 

For stuff on other menus, see [Menus](Menus). 

###Sprites

The `Sprite` of a wireable defines what it looks like on the map. There are two approaches to defining sprites (keep reading before choosing one):

* [`Sprite` (using `objects.png`)](Sprite)
* [`Sprite` (using `sprites.png`)](Sprite \(sprites.png\))

If you're using a sprite that's _already part of the base game_, use the first approach (`objects.png`). All you'll need to do is refer to the existing sprite by its name.

If you want to use a _custom sprite_, use the second approach (`sprites.png`). There's even an [online sprite editor](Chad's Sprite Editor) you can use.

###Consumable Definitions

Add or replace consumables using `BEGIN Object...` definition blocks within [`data/`](data)[`materials.txt`](materials.txt), and make sure to add the `Properties` `Material` setting to denote that the object is a consumable.

A list of known settings is shown below. Bullet points are just for aesthetics (don't include them in your definition). **Bold settings are mandatory**, the others are optional.

**`BEGIN Object`**

* **[`Name`](Name) `<wireableId>`**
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

###Scripting

Wireables will be basically useless without scripting. The key properties your script will need to interact with are:

* [`.Connections`](obj.Connections)
* [`.Triggered`](obj.Triggered)
* [`.TriggeredBy`](obj.TriggeredBy)
* [`.TriggerTime`](obj.TriggerTime)
* [`.Wired`](obj.Wired)

todo: grants.lua

todo: campaign scripting

##Notes

##See Also

* 