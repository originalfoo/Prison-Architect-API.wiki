##Overview


##Definition

The `ArmedGuard` entity is defined in [`materials.txt`](materials.txt).

* [`Name`](Name) `ArmedGuard`
* [`MoveSpeedFactor`](MoveSpeedFactor) `0.500000`
* [`Toughness`](Toughness) `15.0000`
* [`Price`](Price) `-1500`
* [`RenderDepth`](RenderDepth) `2`
* [`ViewRange`](ViewRange) `15`
* [`BlockedBy`](BlockedBy) `Wall`
* [`BlockedBy`](BlockedBy) `StaticObject`
* [`BlockedBy`](BlockedBy) `UtilityStation`
* [`Research`](Research) `Armoury`
* [`Sprite`](Sprite) `ArmedGuard`
* [`SpriteVariants`](SpriteVariants) `4`
* [`Properties`](Properties) `Entity`
* [`Properties`](Properties) `Staff`
* [`Properties`](Properties) `Guard`
* [`Properties`](Properties) `DoesNotTire`
* [`Equipment`](Equipment) `Shotgun`

##Notes

Unlike most other prison staff, armed guards don't get tired.

Armed guards can be assigned to patrols and deployed to rooms.

##[Scripting](Object Scripting Guide)

?

##Example Mods

* [Tired Armed Guards Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=497223473) - makes `ArmedGuard` get tired and rest in `Armoury` using properties such as [`.RestState`](obj.RestState) and [`.Patrol`](obj.Patrol)

##See Also

* [`Guard` (Entity)](Guard \(Entity\))
* [`DogHandler` (Entity)](DogHandler \(Entity\))
* [`Dog` (Entity)](Dog \(Entity\))
* [`RiotGuard` (Entity)](RiotGuard \(Entity\))
* [`Soldier` (Entity)](Soldier \(Entity\))