* [Home](Home)
* [Creating a Mod](Creating a Mod)
* [`data/`](data)
* **[`materials.txt`](materials.txt)**


**Settings:**

> `*` = multi-use per block<br />`...` = `BEGIN...END` block

* [`Name`](Name) `<objectId>`
* [`AttachToWall`](AttachToWall) `true|false`
* [`AutoOrder`](AutoOrder) [`<objectId>`](Objects)
* [`AutoOrderQuantity`](AutoOrderQuantity) `<num>`
* [`BlockedBy *`](BlockedBy) [`<groupId>`](group)
* [`BlockMovement`](BlockMovement) `true|false`
* [`BlockVisibility`](BlockVisibility) `true|fals`
* [`ConstructionTime`](ConstructionTime) `<number>`
* [`Equipment`](Equipment) `<equipmentId>`
* [`Group`](Group) [`<groupId>`](group)
* [`Height`](Height) `<tiles>`
* [`IndoorOutdoor`](IndoorOutdoor) `<mode>`
* [`MadeOf`](MadeOf) `<id>`
* [`MaxStackSize`](MaxStackSize) `<number>`
* [`MoveCost`](MoveCost) `<number>`
* [`MoveSpeedFactor`](MoveSpeedFactor) `<number>`
* [`NumSlots`](NumSlots) `<number>`
* [`NumSprites`](NumSprites) `<number>`
* [`ObjectRequired`](ObjectRequired) [`<consumableId>`](Consumables)
* [`Price`](Price) `<number>`
* [`Properties *`](Properties) `<id>`
* [`RenderDepth`](RenderDepth) `<number>`
* [`RenderPostOffset`](RenderPostOffset) `<number>`
* [`RenderPreOffset`](RenderPreOffset) `<number>`
* [`Research`](Research) [`<researchId>`](Name \(research.txt\))
* [`SoftEdged`](SoftEdged) `<mode>`
* [`Sprite`](Sprite) `<spriteId>`
* [`Sprite ... *`](Sprite \(sprites.png\))
  * `x <offset> y <offset>`
  * `w <offset> h <offset>`
  * [`RotateType`](RotateType) `<mode>`
  * [`Marker ... *`](Marker)
* [`Sprite0..N ... *`](SpriteN)
  * `x <x> y <y>`
* [`SpriteOverlayScale`](SpriteOverlayScale) `<number>`
* [`SpriteScale`](SpriteScale) `<number>`
* [`SpriteType`](SpriteType) `<mode>`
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








Rooms:

Name
Capturable true|false
Requirement...
 MinimumSize x y
 Enclosed
 Secure
 Indoor
 Outdoor
 Object Id <id>
 AdjacentObject Id <id>
LikelyObject... Id <id>
Contraband... Id <id>
Qualification programmeId
Research researchId
Workgroup

Equipment:

Name
Sprite
AttackPower num
RechargeTime num
Properties Weapons
Properties NoImport
Properties Improvised
Properties Metal
Properties Tools
Scale
TwoHanded true|false
Range num
Rotatable true|false - eg. book

Callouts:

Name
Cost num
MaxNumber num
Vehicle vehicleId
Entity entityId
NumEntities
Sprite





