##Overview

##Modding

See [Wireables - Modding](Wireables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Wireable:
```
BEGIN Object  
    Name                 PressurePad
    ConstructionTime     10.0000  
    Price                -100
    RenderDepth          0
    AttachToWall         false 
    BlockedBy            Wall    
    BlockedBy            UtilityStation  
    Sprite               PressurePad
    MadeOf               Composite
    Properties           StaticObject
    Properties           Wired
    Properties           Electrical   
    Research             RemoteAccess 
    Properties           DontAvoid
END    
```
##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 