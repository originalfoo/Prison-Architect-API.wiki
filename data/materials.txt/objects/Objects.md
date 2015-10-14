## Overview

Objects form the vast majority of definitions in `materials.txt` so we've further broken them down in to categories which can be seen in the sidebar. Each category has some distinct patterns in terms of settings used, etc.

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

##[materials.txt](materials.txt)

The following list includes all possible settings applicable to Objects. Bullet points are just for aesthetics (don't include them in your definition). **Bold settings are mandatory**, all other settings are optional.

Note that some may be incompatible with each other or give strange results. For more specific lists of settings, see the various object categories listed in the sidebar.

`BEGIN Object`

* **[`Name`](Name) `<objectId>`**
* [`AttachToWall`](AttachToWall)
* [`AutoOrder`](AutoOrder)
* [`AutoOrderQuantity`](AutoOrderQuantity)
* [`BlockedBy *`](BlockedBy) [`<groupId>`](group)
* [`ConstructionTime`](ConstructionTime)
* [`Equipment`](Equipment) `<equipmentId>`
* [`Group *`](Group) [`<groupId>`](group)
* [`Height`](Height) `<tiles>`
* [`MadeOf`](MadeOf) `<id>`
* [`MaxStackSize`](MaxStackSize) `<number>|-1`
* [`MoveSpeedFactor`](MoveSpeedFactor) `<number>`
* [`NumSlots`](NumSlots) `<number>`
* [`Price`](Price) `<number>`
* [`Properties *`](Properties) `<id>`
* [`RenderDepth`](RenderDepth) `<number>`
* [`RenderPostOffset`](RenderPostOffset) `<number>`
* [`RenderPreOffset`](RenderPreOffset) `<number>`
* [`Research`](Research) [`<researchId>`](Name \(research.txt\))
* [`Sprite`](Sprite) `<spriteId>`
* [`Sprite ... *`](Sprite \(sprites.png\))
  * `x <offset> y <offset>`
  * `w <offset> h <offset>`
  * [`RotateType`](RotateType) `<mode>`
  * [`Marker ... *`](Marker)
* [`SpriteScale`](SpriteScale) `<number>`
* [`SpriteVariants`](SpriteVariants) `<number>`
* [`StackSprite`](StackSprite) `<spriteId>`
* [`Teleportable`](Teleportable) `true|false`
* [`ToolbarSprite`](ToolbarSprite) `<spriteId>`
* [`Toughness`](Toughness) `<number>`
* [`ViewRange`](ViewRange) `<number>`
* [`Width`](Width) `<tiles>`
* [`Workers ...`](Workers)
  * [`Worker *`](Worker) [`<entityId>`](Entities)
* [`Workgroup`](Workgroup) `<id>`

`END`

##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

All objects can be scripted. To learn more, see the [`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua).