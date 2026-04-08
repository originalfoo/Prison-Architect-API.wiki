##Overview

##Modding

See [Wireables - Modding](Wireables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Wireable:
```
BEGIN Object     
    Name                 LogicBridge
    ConstructionTime     10.0000  
    Price                -100
    RenderDepth          3
    AttachToWall         false
    Group                StaticObject
    BlockedBy            StaticObject  
    BlockedBy            UtilityStation  
    Sprite               LogicBridge
    MadeOf               Composite
    Properties           StaticObject
    Properties           Wired
    Properties           Electrical   
    Research             RemoteAccess 
END
```
##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 