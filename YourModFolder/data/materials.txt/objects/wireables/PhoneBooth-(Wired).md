##Overview

##Modding

See [Wireables - Modding](Wireables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Wireable:
```
BEGIN Object     
    Name                 PhoneBooth  
    Width                1  
    Height               1  
    ConstructionTime     10.0000  
    Price                -300  
    RenderDepth          1  
    AttachToWall         true  
    Group                StaticObject
    BlockedBy            Wall  
    BlockedBy            StaticObject  
    BlockedBy            UtilityStation  
    Sprite               PhoneBooth
    MadeOf               Composite
    Properties           StaticObject
    Properties           Wired
END
```
##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 