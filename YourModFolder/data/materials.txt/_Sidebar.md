^ Open "Pages" to Search  
***

* [Home](Home)
* [`YourModFolder/`](YourModFolder)
* [`data/`](data) **[`materials.txt`](materials.txt)**

***

**Settings:**

> `*` = multi-use per block<br />`...` = `BEGIN...END` block

* [`Name`](Name) `<objectId>`
* [`AttachToWall`](AttachToWall) `true|false`
* [`AttackPower`](AttackPower) `<number>`
* [`AutoOrder`](AutoOrder) [`<objectId>`](Objects)
* [`AutoOrderQuantity`](AutoOrderQuantity) `<num>`
* [`BlockedBy *`](BlockedBy) [`<groupId>`](group)
* [`BlockMovement`](BlockMovement) `true|false`
* [`BlockVisibility`](BlockVisibility) `true|fals`
* [`Capturable`](Capturable) `true|false`
* [`ConstructionTime`](ConstructionTime) `<time>`
* [`Contraband ... *`](Contraband) `<eqipId>`
* [`Entity`](Entity) [`<entityId>`](Entities)
* [`Equipment`](Equipment) `<equipmentId>`
* [`Group`](Group) [`<groupId>`](group)
* [`Height`](Height) `<tiles>`
* [`IndoorOutdoor`](IndoorOutdoor) `<mode>`
* [`LikelyObject ... *`](LikelyObject) `<objId>`
* [`MadeOf`](MadeOf) `<id>`
* [`MaxNumber`](MaxNumber) `<number>`
* [`MaxStackSize`](MaxStackSize) `<number>`
* [`MoveCost`](MoveCost) `<number>`
* [`MoveSpeedFactor`](MoveSpeedFactor) `<number>`
* [`NumEntities`](NumEntities) `<number>`
* [`NumSlots`](NumSlots) `<number>`
* [`NumSprites`](NumSprites) `<number>`
* [`ObjectRequired`](ObjectRequired) [`<consumableId>`](Consumables)
* [`Price`](Price) `<number>`
* [`Properties *`](Properties) `<id>`
* [`Qualification`](Qualification) <progId>
* [`Range`](Range) `<tiles>`
* [`RechargeTime`](RechargeTime) <time>
* [`RenderDepth`](RenderDepth) `<number>`
* [`RenderPostOffset`](RenderPostOffset) `<number>`
* [`RenderPreOffset`](RenderPreOffset) `<number>`
* [`Requirement ... *`](Requirement) `<id>`
* [`Research`](Research) [`<researchId>`](Name \(research.txt\))
* [`Rotatable`](Rotatable) `true|false`
* [`Scale`](Scale) `<number>`
* [`SoftEdged`](SoftEdged) `<mode>`
* [`Sprite`](Sprite) `<spriteId>`
* [`Sprite ... *`](Sprite \(sprites.png\))
  * `x <offset> y <offset>`
  * `w <offset> h <offset>`
  * [`RotateType`](RotateType) `<mode>`
  * [`Marker ... *`](Marker)
* [`Sprite0..N ... *`](SpriteN)
  * `x <x> y <y>`
* [`SpriteOverlayScale`](SpriteOverlayScale) `<num>`
* [`SpriteScale`](SpriteScale) `<number>`
* [`SpriteType`](SpriteType) `<mode>`
* [`SpriteVariants`](SpriteVariants) `<number>`
* [`StackSprite`](StackSprite) `<spriteId>`
* [`Teleportable`](Teleportable) `true|false`
* [`ToolbarSprite`](ToolbarSprite) `<spriteId>`
* [`Toughness`](Toughness) `<number>`
* [`TwoHanded`](TwoHanded) `true|false`
* [`Vehicle`](Vehicle) `<vehicleId>`
* [`ViewRange`](ViewRange) `<tiles>`
* [`Width`](Width) `<tiles>`
* [`Workers ...`](Workers)
  * [`Worker *`](Worker) [`<entityId>`](Entities)
* [`Workgroup`](Workgroup) `<id>`








Rooms:

Name
Capturable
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





