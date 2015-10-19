##Overview

These entities are members of security staff who keep `Prisoner` entities under control with lethal force.

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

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

###[`data/`](data)[`scripts/`](scripts)

`ArmedGuard` entities expose the following [Properties](Object Properties):

* - [`.Age`](obj.Age) - not checked
* [`.AnimateRotation`](obj.AnimateRotation)
* [`.AnimateVelocity`](obj.AnimateVelocity)
* - [`.Attacker`](obj.Attacker) - not checked
* [`.BodyArmour`](obj.BodyArmour)
* [`.Carried`](obj.Carried)
* [`.CarrierId`](obj.CarrierId)
* [`.Carrying`](obj.Carrying)
* [`.Damage`](obj.Damage)
* [`.Dest`](obj.Dest)
* [`.Energy`](obj.Energy)
* [`.Equipment`](obj.Equipment)
* [`.FollowerId`](obj.FollowerId)
* [`.Gang`](obj.Gang) - always in gang `0` (white)
* [`.Id`](obj.Id)
* [`.JobId`](obj.JobId)
* [`.Name`](obj.Name)
* - [`.Office`](obj.Office) - not checked
* [`.Or`](obj.Or)
* [`.Patrol`](obj.Patrol)
* [`.PlayerOrderPos`](obj.PlayerOrderPos)
* [`.Pos`](obj.Pos)
* [`.RestState`](obj.RestState)
* - [`.Slot0..7`](obj.Slot0..7) - unreliable on entities, may crash game
* [`.Station`](obj.Station)
* [`.SubType`](obj.SubType)
* - [`.TargetObject`](obj.TargetObject) - not checked
* [`.Tooltip`](obj.Tooltip)
* [`.Type`](obj.Type)
* [`.Vel`](obj.Vel)
* [`.Walls`](obj.Walls)
* - [`.Weight`](obj.Weight) - not checked
* - [`.WorldObject`](obj.WorldObject) - always returns nil

They also expose the usual [Methods](Object Methods).

##Example Mods

* [Tired Armed Guards Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=497223473) - makes `ArmedGuard` get tired and rest in `Armoury` using properties such as [`.RestState`](obj.RestState) and [`.Patrol`](obj.Patrol)

##See Also

* [`Dog` (Entity)](Dog \(Entity\))
* [`Guard` (Entity)](Guard \(Entity\))
* [`DogHandler` (Entity)](DogHandler \(Entity\))
* [`RiotGuard` (Entity)](RiotGuard \(Entity\))
* [`Soldier` (Entity)](Soldier \(Entity\))