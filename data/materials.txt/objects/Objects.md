## Overview

Objects form the vast majority of definitions in `materials.txt` so we've further broken them down in to categories which can be seen in the sidebar. Each category has some distinct patterns in terms of settings used, etc.

##materials.txt

The following list includes all possible settings applicable to Objects. Note that some may be incompatible with each other or give strange results. For more specific lists of settings, see the various object categories listed in the sidebar.

`BEGIN Object`

* [`Name`](Name) `<objectId>`
* [`AttachToWall`](AttachToWall) `true|false`
* [`AutoOrder`](AutoOrder) `<objectId>`
* [`AutoOrderQuantity`](AutoOrderQuantity) `<number>`
* [`BlockedBy *`](BlockedBy) `<groupId>`
* [`ConstructionTime`](ConstructionTime) `<number>`
* [`Equipment`](Equipment) `<equipmentId>`
* [`Group *`](Group) `<groupId>`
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
* [`Research`](Research) `<researchId>`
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
  * [`Worker *`](Worker) `<entityId>`
* [`Workgroup`](Workgroup) `<id>`

`END`

##[Scripting](Object Scripting Guide)

All objects can be scripted. To learn more, see the [Object Scripting Guide](Object Scripting Guide).