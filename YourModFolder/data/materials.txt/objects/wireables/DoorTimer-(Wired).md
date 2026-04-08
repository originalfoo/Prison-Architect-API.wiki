##Overview

##Modding

See [Wireables - Modding](Wireables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Wireable:
```
BEGIN Object
    Name                 DoorTimer
    ConstructionTime     20.0
    Price                -1000
    AttachToWall         false
    Group                StaticObject
    BlockedBy            Wall  
    BlockedBy            StaticObject  
    BlockedBy            UtilityStation 
    Sprite               DoorTimer
    ToolbarSprite        DoorTimer    
    MadeOf               Composite    
    Properties           StaticObject
    Properties           Electrical
    Properties           Wired
    Research             RemoteAccess
END   
```
##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 