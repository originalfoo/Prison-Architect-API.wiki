## Overview

![Prisoner](./ui/menus/staff/Prisoner.png)

Represents a prisoner, and has a vast array of properties.

## Modding

The following modding options are available...

### [`data/`](data)[`materials.txt`](materials.txt)

The `Prisoner` entity is defined in [`materials.txt`](materials.txt):

```txt
BEGIN Object     
    Name                 Prisoner  
    MoveSpeedFactor      0.500000  
    Toughness            20.0000  
    RenderDepth          2  
    BlockedBy            Wall  
    BlockedBy            StaticObject  
    BlockedBy            UtilityStation  
    Sprite               Prisoner  
    Properties           Entity
    Properties           DoesNotTire
    ZombieTier           Low
END
```
## Notes

`Prisoner` entities have the most extensive range of features of all [Objects](Objects), yet alone [Entities](Entities), giving each one a unique character.

They can perform a wide range of tasks including working, fighting, satisfying needs, escaping, etc.

### [`data/`](data)[`scripts/`](scripts)

Prisoner entities expose the following [Properties](Object Properties):

* [`.Age`](obj.Age)
* [`AiSetTarget`](obj.AiSetTarget)
* [`.AiWalkSpeed`](obj.AiWalkSpeed)
* [`.AnimateRotation`](obj.AnimateRotation)
* [`.AnimateVelocity`](obj.AnimateVelocity)
* [`.Attacker`](obj.Attacker)
* [`.AttackTimer`](obj.AttackTimer)
* [`.AvailableMoney`](obj.AvailableMoney)
* [`.AvatarControl`](obj.AvatarControl) - only in escape mode
* [`.BoilingPoint`](obj.BoilingPoint)
* [`.BookInCell`](obj.BookInCell)
* [`.Carried`](obj.Carried)
* [`.CarrierId`](obj.CarrierId)
* [`.Carrying`](obj.Carrying)
* [`.CarryingBook`](obj.CarryingBook)
* [`.Category`](obj.Category)
* [`.CellId`](obj.CellId)
* [`.CellIdTimer`](obj.CellIdTimer)
* [`.CutsceneActor`](obj.CutsceneActor)
* [`.Damage`](obj.Damage)
* [`.Dest`](obj.Dest)
* [`.Energy`](obj.Energy)
* [`.Entity`](obj.Entity)
* [`.Equipment`](obj.Equipment)
* [`.FailedToFindCell`](obj.FailedToFindCell)
* [`.FeedJobId`](obj.FeedJobId)
* [`.FollowerId`](obj.FollowerId)
* [`.Gang`](obj.Gang)
* - [`.Garbage`](obj.Garbage) - wat?!
* [`.HealingJobId`](obj.HealingJobId)
* [`.Hidden`](obj.Hidden)
* [`.Hostage`](obj.Hostage)
* [`.Id`](obj.Id)
* - [`.IsExternalTeacher`](obj.IsExternalTeacher) - always `false` for prisoners, obviously
* [`.IsNewIntake`](obj.IsNewIntake)
* [`.JobId`](obj.JobId)
* [`.LastAte`](obj.LastAte)
* [`.LastTreated`](obj.LastTreated)
* [`.LastVisitors`](obj.LastVisitors)
* [`.LeavingMap`](obj.LeavingMap)
* [`.Loaded`](obj.Loaded)
* - [`.Locked`](obj.Locked) - isn't this door-specific?
* [`.Misbehaviour`](obj.Misbehaviour)
* [`.Naked`](obj.Naked)
* [`.Name`](obj.Name)
* [`.Needs`](obj.Needs)
* [`.Or`](obj.Or)
* [`.PermitPlayerControl`](obj.PermitPlayerControl)
* [`.PlayerOrderPos`](obj.PlayerOrderPos)
* [`.Pos`](obj.Pos)
* [`.Prisoner`](obj.Prisoner) - always `true` for prisoners
* [`.ReloadTimer`](obj.ReloadTimer)
* [`.RequiredCellType`](obj.RequiredCellType)
* [`.RestState`](obj.RestState)
* [`.Shackled`](obj.Shackled)
* - [`.Slot0..7`](obj.Slot0..7) - unreliable on entities (can crash game)
* [`.SnitchTimer`](obj.SnitchTimer)
* - [`.Station`](obj.Station) - possibly only guard staff?
* [`.StatusEffects`](obj.StatusEffects)
* [`.SubType`](obj.SubType)
* [`.TargetObject`](obj.TargetObject)
* [`.Timer`](obj.Timer)
* [`.TimeOfLastMisconduct`](obj.TimeOfLastMisconduct)
* [`.Tooltip`](obj.Tooltip)
* [`.Type`](obj.Type)
* [`.UnlockingDoor`](obj.UnlockingDoor)
* [`.Vel`](obj.Vel)
* [`.Walls`](obj.Walls)
* [`.WatchingFight`](obj.WatchingFight)
* [`.WorldObject`](obj.WorldObject)

They also expose the usual [Methods](Object Methods)

## See Also

* [`Avatar (Entity)`](Avatar-\(Entity\)) - player entity in escape mode