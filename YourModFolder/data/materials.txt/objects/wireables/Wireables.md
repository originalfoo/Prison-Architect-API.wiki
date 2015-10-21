##Overview

Wireables are a special category of [Objects](Objects) which can be connected together with data wires, allowing them to send signals to one another.

##Modding

The following modding options are available...

###Menus & Menu Icons

Wireables appear in the [Utilities](Utilities) menu, so long as they have the following settings in the definition block (see Wireable Definitions later).

* [`Name`](Name) `<wireableId>`
* [`Price`](Price) - `0` or above
* [`ConstructionTime`](ConstructionTime) - `0` or above (`-1` removes from menu)
* [`Properties`](Properties) [`Wired`](Wired)
 
For stuff on other menus, see [Menus](Menus). 

###Sprites

The `Sprite` of a wireable defines what it looks like on the map. There are two approaches to defining sprites (keep reading before choosing one):

* [`Sprite` (using `objects.png`)](Sprite)
* [`Sprite` (using `sprites.png`)](Sprite \(sprites.png\))

If you're using a sprite that's _already part of the base game_, use the first approach (`objects.png`). All you'll need to do is refer to the existing sprite by its name.

If you want to use a _custom sprite_, use the second approach (`sprites.png`). There's even an [online sprite editor](Chad's Sprite Editor) you can use.

###Wireable Definitions

Add or replace wireables using `BEGIN Object...` definition blocks within [`data/`](data)[`materials.txt`](materials.txt), and make sure to add the `Properties` `Wired` setting to denote that the object is a wireable.

A list of known settings is shown below. Bullet points are just for aesthetics (don't include them in your definition). **Bold settings are mandatory**, the others are optional.

**`BEGIN Object`**

* **[`Name`](Name) `<objectId>`**
* [`AttachToWall`](AttachToWall) `true|false`
* [`BlockedBy *`](BlockedBy) [`<groupId>`](group)
* [`ConstructionTime`](ConstructionTime) `<number>`
* [`Group *`](Group) [`<groupId>`](group)
* [`Height`](Height) `<tiles>`
* [`MadeOf`](MadeOf) `Composite`
* [`MoveSpeedFactor`](MoveSpeedFactor) `<number>`
* [`NumSlots`](NumSlots) `<number>` - must also define markers (see `Sprite` settings)
* [`Price`](Price) `<number>`
* [`Properties *`](Properties) `<id>`
* **[`Properties`](Properties) [`Wireable`](Wireable)**
* [`RenderDepth`](RenderDepth) `<number>` - usually `2` or `3`
* [`Research`](Research) [`<researchId>`](Name \(research.txt\))
* [`Sprite`](Sprite) [`<spriteId>`](objects.spritebank) - using [`objects.png`](objects.png)
* [`Sprite ... *`](Sprite \(sprites.png\)) - using [`sprites.png`](sprites.png)
  * `x <offset> y <offset>`
  * `w <offset> h <offset>`
  * [`RotateType`](RotateType) `<mode>`
  * [`Marker ... *`](Marker)
* [`SpriteScale`](SpriteScale) `<number>`
* [`SpriteVariants`](SpriteVariants) `<number>`
* [`Teleportable`](Teleportable) `true|false`
* [`ToolbarSprite`](ToolbarSprite) [`<spriteId>`](objects.spritebank)
* [`Toughness`](Toughness) `<number>`
* [`Width`](Width) `<tiles>`

**`END`**

###Scripting

Wireables will be basically useless without scripting.

**[`data/`](data)[`scripts/`](scripts):**

The key properties your script will need to interact with are:

* [`.Connections`](obj.Connections)
* [`.Triggered`](obj.Triggered)
* [`.TriggeredBy`](obj.TriggeredBy)
* [`.TriggeredTime`](obj.TriggeredTime)
* [`.Wired`](obj.Wired)

Also of interest are:

* [`.ExternalPower`](obj.ExternalPower)
* [`.Powered`](obj.Powered)

todo: grants.lua

todo: campaign scripting

##Notes

##See Also

* 