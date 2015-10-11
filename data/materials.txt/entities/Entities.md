## Overview

Entity objects define all the people in your prison, including staff, prisoners, contractors and call-in services.

Standard game entities are listed in the sidebar -->

## [materials.txt](materials.txt)

All entities are defined in [`materials.txt`](materials.txt).

A list of applicable settings (and common values, where applicable) is shown below in alphabetical order. **Bold** settings are mandatory, all other settings are optional.

* **[`Name`](Name)**
* [`BlockedBy`](BlockedBy) `Wall`
* [`BlockedBy`](BlockedBy) `StaticObject`
* [`BlockedBy`](BlockedBy) `UtilityStation`
* [`Equipment`](Equipment)
* [`MoveSpeedFactor`](MoveSpeedFactor)
* [`Price`](Price)
* [`Properties`](Properties) `Administrator`
* [`Properties`](Properties) `DoesNotTire`
* **[`Properties`](Properties) `Entity`**
* [`Properties`](Properties) `Guard`
* [`Properties`](Properties) `Staff`
* **[`RenderDepth`](RenderDepth) `2`**
* [`Research`](Research)
* **[`Sprite`](Sprite)**
* [`SpriteVariants`](SpriteVariants)
* [`Toughness`](Toughness)
* [`ViewRange`](ViewRange)

##Notes

In order for an entity to appear on the "Staff" menu a price must be defined (even if it is `0`).

While the three `BlockedBy` values are optional, they are almost always specified otherwise entities would start walking through walls, etc.

The standard `RenderDepth` for all entities is `2` - anything below that appears behind the entity, anything above it appears in front of the entity.