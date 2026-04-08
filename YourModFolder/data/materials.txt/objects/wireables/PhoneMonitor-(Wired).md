##Overview

##Modding

See [Wireables - Modding](Wireables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Wireable:
```
BEGIN Object     
    Name                 PhoneMonitor
    Width                1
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
    Sprite               PhoneMonitor
    ToolbarSprite        PhoneMonitor
    MadeOf               Composite
    Properties           StaticObject
    Properties           Electrical
    Properties           Wired
    Properties           RoomSpecific 
    Research             Cctv
END
```
##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 