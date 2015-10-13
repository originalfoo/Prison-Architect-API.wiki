* [Home](Home)
* [Creating a Mod](Creating a Mod)
* [`data/`](data)
* **[`materials.txt`](materials.txt)**

**All Settings:**

> `*` = multi-use per block<br />`...` = `BEGIN...END` block

* [`Name`](Name) `<objectId>`
* [`AttachToWall`](AttachToWall) `true|false`
* [`AutoOrder`](AutoOrder) [`<objectId>`](Objects)
* [`AutoOrderQuantity`](AutoOrderQuantity) `<num>`
* [`BlockedBy *`](BlockedBy) [`<groupId>`](group)
* [`ConstructionTime`](ConstructionTime) `<number>`
* [`Equipment`](Equipment) `<equipmentId>`
* [`Group`](Group) [`<groupId>`](group)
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

TODO:


Materials:

Name
BlockMovement true|false
BlockVisibility true|false
MoveCost num
SoftEdged mode
IndoorOutdoor mode
Price
ConstructionTime -1 = not on menu
SpriteType mode
SpriteOverlayScale
NumSprites
BEGIN Sprite0... x y END
ObjectRequired materialId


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





