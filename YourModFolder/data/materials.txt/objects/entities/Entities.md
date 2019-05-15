## Overview

![Staff](./ui/toolbar/Staff.png)

Entities are a category of [Objects](Objects) that define people - including staff, prisoners, visitors and any other person you see on the map.

## Modding

The following modding options are available...

### Menus & Menu Icons

Entities will appear on the "Staff" menu, but only if they have the following settings:

* [`Name`](Name) `<entityId>`
* [`Price`](Price) - if `0`, `-1`, or not defined, the entity will _not_ appear on menu
* [`Properties`](Properties) [`Entity`](Entity)

Things on other menus require different settings. For more information see [Menus](Menus).

The menu icon is defined either by [`ToolbarSprite`](ToolbarSprite) setting or the first defined `Sprite`...

### Sprites

The `Sprite` of an entity defines what it looks like on the map. There are two approaches to defining sprites (keep reading before choosing one):

* [`Sprite` (using `objects.png`)](Sprite)
* [`Sprite` (using `sprites.png`)](Sprite \(sprites.png\))

If you're using a sprite that's _already part of the base game_, use the first approach (`objects.png`). All you'll need to do is refer to the existing sprite by its name.

_Note: Entity sprites in the base game are actually in `people.png`, which is silently merged with `objects.png` when the game loads. For more information on that weirdness, see [`objects.spritebank`](objects.spritebank)._

If you want to use a _custom sprite_, use the second approach (`sprites.png`). There's even an [online sprite editor](Chad's Sprite Editor) you can use.

#### Entity Gender

The gender of most entities is defined by their sprite, which can be accessed via scripting [`.SubType`](obj.SubType) property; as most sprite indexes depict males, _only the female indexes are listed below_:

* Guard: 3
* DogHandler: 3
* Cook: 3
* Janitor: 3
* Gardener: 3
* Doctor: 0, 2
* Workman: 3
* ArmedGuard: 0
* Accountant: 0

Note: This list is incomplete.

### Entity Definitions

Add or replace entities using `BEGIN Object...` definition blocks within [`data/`](data)[`materials.txt`](materials.txt), and make sure to add the `Properties` `Entity` setting to denote that the object is an entity.

A list of known settings is shown below. Bullet points are just for aesthetics (don't include them in your definition). **Bold settings are mandatory**, the others are optional.

**`BEGIN Object`**

* **[`Name`](Name) `<entityId>`**
* [`BlockedBy`](BlockedBy) [`Wall`](Group#wall)
* [`BlockedBy`](BlockedBy) [`StaticObject`](Group#staticobject)
* [`BlockedBy`](BlockedBy) [`UtilityStation`](Group#utilitystation)
* [`Equipment`](Equipment)
* [`MoveSpeedFactor`](MoveSpeedFactor)
* [`Price`](Price)
* [`Properties`](Properties) [`Administrator`](Administrator)
* [`Properties`](Properties) [`DoesNotTire`](DoesNotTire)
* **[`Properties`](Properties) [`Entity`](Entity)**
* [`Properties`](Properties) [`Guard`](Guard)
* [`Properties`](Properties) [`Scriptable`](Scriptable) - required if you want to script the entity
* [`Properties`](Properties) [`Staff`](Staff)
* [`RenderDepth`](RenderDepth) `2`
* [`Research`](Research)
* **[`Sprite`](Sprite)**
* [`SpriteVariants`](SpriteVariants)
* [`Toughness`](Toughness)
* [`ViewRange`](ViewRange)

**`END`**

### Scripting

The entities themselves can be scripted, or you can interact with them via the script of some other object.

**[`data/`](data)[`scripts/`](scripts):**

The following [Object properties](Object properties) are common to all entities:

* list

Depending on the entity, there will be additional properties, especially in the case of `Prisoner`. For more details, see the links in the sidebar.

todo: grants.lua

todo: campaign scripting

## Notes

While the three `BlockedBy` settings are optional, they are always specified otherwise entities would start walking through walls, etc.

The standard `RenderDepth` for all entities is `2` - anything below that appears behind the entity layer, anything above it appears in front of the entity layer. A notable mod that uses a different value is the Aviation mod (see Mod Examples below).

## Example Mods

Basic customization:

* [Improved Staff Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=254672134) - increases `ViewRange` of range of `Workman` and `Gardener` entities
* [Consuela the janitor Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=517565887) - changes sprite of `Janitor` entities

Scripting examples:

* [Tired Armed Guards Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=497223473) - makes `ArmedGuard` get tired and rest in `Armoury`
* [Aviation Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=384096586) - uses entities to create helicopters that fly in prisoners and emergency services!
* [Chad's Drinks Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=373758059) - provides a service engineer that goes round fixing things
* [Developer Utility Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=496092460) - uses entities simply to run scripts (clever use of the fact they don't need constructing)
* [Automated Gang Sorter Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=504869556) - sets prisoner uniform colour based on gang affiliation
* [Prisoner Suppressor Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=507507010) - suppresses prisoners
* [SCP Architect: Euclid Pack Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=531982135) - adds some unusual entities that do unusual things :)

## See Also

* [`data/`](data)[`materials.txt`](materials.txt):
 * [Callouts](Callouts)
 * [Vehicles](Vehicles)
* [`data/`](data)[`scripts/`](scripts):