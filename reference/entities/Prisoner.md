##Overview

This entity object represents a prisoner, and has a vast array of properties.

##Definition

The `Prisoner` entity is defined in `[materials.txt](materials.txt)`:

```
# Taken from PA v1.0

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
END
```

##Scripting

Prisoner entities are known to have at least the following properties:

* Age
* AnimateRotation
* AnimateVelocity
* Attacker
* BodyArmour ?
* BoilingPoint
* Carried
* CarrierId
* Carrying
* Category
* CellId
* Damage
* Dest
* Energy ?
* Equipment
* FollowerId
* Gang
* Id
* JobId
* Misbehaviour
* Name
* Needs
* Or
* Patrol ?
* PlayerOrderPos
* Pos
* RestState ?
* Slot0..7
* Station ?
* StatusEffects
* SubType
* TargetObject ?
* Tooltip
* Type
* Vel
* Walls
* WorldObject ?