##Overview

This entity object represents a prisoner, and has a vast array of properties.

##Definition

The `Prisoner` entity is defined in [`materials.txt`](materials.txt):

* [`Name`](Name) `Prisoner`
* [`MoveSpeedFactor`](MoveSpeedFactor) `0.500000`
* [`Toughness`](Toughness) `20.0000`
* [`RenderDepth`](RenderDepth) `2`

```
BEGIN Object     
    RenderDepth          2  
    BlockedBy            Wall  
    BlockedBy            StaticObject  
    BlockedBy            UtilityStation  
    Sprite               Prisoner  
    Properties           Entity
    Properties           DoesNotTire
END
```

##[Scripting](Object Scripting Guide)

Prisoner entities are known to have at least the following properties:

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
* [`.Tooltip`](obj.Tooltip)
* [`.Type`](obj.Type)
* [`.Vel`](obj.Vel)
* [`.Walls`](obj.Walls)
* - [`.Weight`](obj.Weight) - not sure?
* - [`.WorldObject`](obj.WorldObject) - doesn't seem to do anything

Several [Methods](Methods) are also exposed.

## See Also

* [Avatar (Entity)](Avatar \(Entity\)) - player entity in escape mode