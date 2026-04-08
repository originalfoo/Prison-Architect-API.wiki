##Overview

##Modding

See [Wireables - Modding](Wireables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Wireable:
```
BEGIN Object     
    Name                 DoorControlSystem
    Width                2  
    Height               1  
    ConstructionTime     30.0000  
    Price                -1000  
    Toughness            30
    RenderDepth          1  
    AttachToWall         false
    Group                StaticObject
    BlockedBy            Wall  
    BlockedBy            StaticObject  
    BlockedBy            UtilityStation  
    Sprite               DoorControlSystem    
    MadeOf               Composite
    Properties           StaticObject
    Properties           Electrical
    Properties           Wired
    Properties           RoomSpecific  
    Research             RemoteAccess
END
```
##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 