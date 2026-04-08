##Overview

##Modding

See [Wireables - Modding](Wireables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Wireable:
```
BEGIN Object  
    Name                 StatusLight
    ConstructionTime     2.0000  
    Price                -50
    RenderDepth          1
    AttachToWall         false
    Group                StaticObject
    BlockedBy            StaticObject  
    BlockedBy            UtilityStation  
    Sprite               StatusLight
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