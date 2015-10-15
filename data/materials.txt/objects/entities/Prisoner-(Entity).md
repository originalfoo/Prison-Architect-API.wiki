##Overview

![Prisoner](./ui/toolbar/menus/prisoners/Prisoner.png)

Represents a prisoner, and has a vast array of properties.

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

The `Prisoner` entity is defined in [`materials.txt`](materials.txt):

`BEGIN Object`

* [`Name`](Name) `Prisoner`
* [`MoveSpeedFactor`](MoveSpeedFactor) `0.500000`
* [`Toughness`](Toughness) `20.0000`
* [`RenderDepth`](RenderDepth) `2`
* [`BlockedBy`](BlockedBy) `Wall`
* [`BlockedBy`](BlockedBy) `StaticObject`
* [`BlockedBy`](BlockedBy) `UtilityStation`
* [`Sprite`](Sprite) `Prisoner`
* [`Properties`](Properties) `Entity`
* [`Properties`](Properties) `DoesNotTire`

`END`

##Notes

`Prisoner` entities have the most extensive range of features of all [Objects](Objects), yet alone [Entities](Entities), giving each one a unique character.

They can perform a wide range of tasks including working, fighting, satisfying needs, escaping, etc.

###[`data/`](data)[`scripts/`](scripts)

Prisoner entities expose the following [Properties](Object Properties):

* [`.Age`](obj.Age)
* [`.AnimateRotation`](obj.AnimateRotation)
* [`.AnimateVelocity`](obj.AnimateVelocity)
* [`.Attacker`](obj.Attacker)
* [`.AvatarControl`](obj.AvatarControl) - only in escape mode
* - [`.BodyArmour`](obj.BodyArmour) - possibly only guard staff?
* [`.BoilingPoint`](obj.BoilingPoint)
* [`.Carried`](obj.Carried)
* [`.CarrierId`](obj.CarrierId)
* [`.Carrying`](obj.Carrying)
* [`.Category`](obj.Category)
* [`.CellId`](obj.CellId)
* [`.CellIdTimer`](obj.CellIdTimer)
* [`.Damage`](obj.Damage)
* [`.Dest`](obj.Dest)
* - [`.Energy`](obj.Energy) - possibly only guard staff?
* [`.Equipment`](obj.Equipment)
* [`.FollowerId`](obj.FollowerId)
* [`.Gang`](obj.Gang)
* [`.Id`](obj.Id)
* [`.JobId`](obj.JobId)
* [`.Misbehaviour`](obj.Misbehaviour)
* [`.Name`](obj.Name)
* [`.Needs`](obj.Needs)
* [`.Or`](obj.Or)
* - [`.Patrol`](obj.Patrol) - possibly only guard staff?
* [`.PlayerOrderPos`](obj.PlayerOrderPos)
* [`.Pos`](obj.Pos)
* - [`.RestState`](obj.RestState) - possibly only guard staff?
* - [`.Slot0..7`](obj.Slot0..7) - unreliable on entities (can crash game)
* - [`.Station`](obj.Station) - possibly only guard staff?
* [`.StatusEffects`](obj.StatusEffects)
* [`.SubType`](obj.SubType)
* [`.TargetObject`](obj.TargetObject)
* [`.Timer`](obj.Timer)
* [`.Tooltip`](obj.Tooltip)
* [`.Type`](obj.Type)
* [`.Vel`](obj.Vel)
* [`.Walls`](obj.Walls)
* - [`.Weight`](obj.Weight) - not sure?
* - [`.WorldObject`](obj.WorldObject) - doesn't seem to do anything

They also expose the usual [Methods](Object Methods)

## See Also

* [Avatar (Entity)](Avatar \(Entity\)) - player entity in escape mode