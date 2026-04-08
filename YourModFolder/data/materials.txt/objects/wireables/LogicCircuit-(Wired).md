##Overview

##Modding

See [Wireables - Modding](Wireables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Wireable:
```
BEGIN Object     
    Name                 LogicCircuit
    ConstructionTime     10.0000  
    Price                -100
    RenderDepth          3
    AttachToWall         false
    Group                StaticObject
    BlockedBy            StaticObject  
    BlockedBy            UtilityStation  
    Sprite               CircuitBox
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