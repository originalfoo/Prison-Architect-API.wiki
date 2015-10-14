##Overview

![Staff](./ui/toolbar/Staff.png)

Entity objects define all the people in your prison, including staff, prisoners, contractors and call-in services.

Standard game entities are listed in the sidebar.

##Notes

In order for an entity to appear on the "Staff" menu a [`Price`](Price) must be defined (even if it is `0`), and the [`ConstructionTime`](ConstructionTime) must be greater than or equal to `0`.

While the three `BlockedBy` settings are optional, they are always specified otherwise entities would start walking through walls, etc.

The standard `RenderDepth` for all entities is `2` - anything below that appears behind the entity layer, anything above it appears in front of the entity layer. A notable mod that uses a different value is the Aviation mod (see scripted examples below).

[`Administrator`](Administrator) staff, who crave [`Equipment`](Equipment) `Clipboard`, each require an [`Office` (Room)](Office \(Room\)) before they become active or can carry out any assigned research tasks defined in [`research.txt`](research.txt) (see [`Admin`](Admin \(research.txt\)) setting).

## [`data/`](data)[`materials.txt`](materials.txt)

All entities are defined in [`materials.txt`](materials.txt).

A list of applicable settings (and common values, where applicable) is shown below in alphabetical order. **Bold** settings are mandatory, all other settings are optional.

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

##Example Mods

Basic customisations:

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

##See Also

* [Callouts](Callouts)
* [Vehicles](Vehicles)