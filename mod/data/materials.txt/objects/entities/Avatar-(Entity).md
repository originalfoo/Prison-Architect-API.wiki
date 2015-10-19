> This entity needs further investigation

##Overview

![Avatar](./ui/menus/staff/Avatar.png)

Represents the player's character in escape mode games.

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

The Avatar entity is defined in [`materials.txt`](materials.txt).

`BEGIN Object`

* [`Name`](Name) `Avatar`
* [`Toughness`](Toughness) `100.000`
* [`RenderDepth`](RenderDepth) `2`
* [`ViewRange`](ViewRange) `12`
* [`Sprite`](Sprite) `Sonny` 
* [`Properties`](Properties) `Entity`

`END`

##Notes

This entity seems to be only applicable to "Escape Mode".

This unique entity represents the end-user when they are playing the game as a [`Prisoner`](Prisoner \(Entity\)) rather than a [`Warden`](Warden \(Entity\)). Unlike all other entities, which are essentially NPCs, the `Avatar` provides a wide range of interactions which are directly controlled by the player.

> The avatar is greatly enhanced (in terms of user control and features) in the v1.0 release. Prior to that (in the alpha releases) the avatar was heavily nerfed.

There are three scenarios which cause this entity to appear on the map:

* **Sandbox failure conditions** - warden gets arrested for corporate crimes
* **Escape mode** - player starts game as a prisoner and tries to escape
* **Spawned by script** - scripts can spawn an avatar (currently untested)

While the `Avatar` defaults to using the `Sonny` sprite, the user can change to any other sprite via the "Names in the game" screen (big list of prisoners).

###[`data/`](data)[`scripts/`](scripts)

`Avatar` entities expose the following [Properties](Object Properties):

* - [`.Age`](obj.Age) - need to confirm
* [`.AnimateRotation`](obj.AnimateRotation)
* [`.AnimateVelocity`](obj.AnimateVelocity)
* [`.Attacker`](obj.Attacker)
* [`.AvatarControl`](obj.AvatarControl) - only in escape mode
* - [`.BodyArmour`](obj.BodyArmour) - possibly only guard staff?
* [`.Carried`](obj.Carried)
* [`.CarrierId`](obj.CarrierId)
* [`.Carrying`](obj.Carrying)
* - [`.Category`](obj.Category) - possibly only prisoners?
* [`.CellId`](obj.CellId)
* [`.CellIdTimer`](obj.CellIdTimer)
* [`.Damage`](obj.Damage)
* [`.Dest`](obj.Dest)
* - [`.Energy`](obj.Energy) - possibly only guard staff?
* [`.Equipment`](obj.Equipment)
* [`.FollowerId`](obj.FollowerId)
* - [`.Gang`](obj.Gang) - possibly only prisoners?
* [`.Id`](obj.Id)
* - [`.JobId`](obj.JobId) - need to check
* - [`.Misbehaviour`](obj.Misbehaviour) - possibly only prisoners?
* [`.Name`](obj.Name)
* - [`.Needs`](obj.Needs) - possibly only prisoners?
* [`.Or`](obj.Or)
* - [`.Patrol`](obj.Patrol) - possibly only guard staff?
* [`.PlayerOrderPos`](obj.PlayerOrderPos)
* [`.Pos`](obj.Pos)
* - [`.RestState`](obj.RestState) - possibly only guard staff?
* - [`.Slot0..7`](obj.Slot0..7) - unreliable on entities (can crash game)
* - [`.Station`](obj.Station) - possibly only guard staff?
* - [`.StatusEffects`](obj.StatusEffects) - possibly only prisoners?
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

##See Also

* [`Warden` (Entity)](Warden \(Entity\))
* [`Prisoner` (Entity)](Prisoner \(Entity\))