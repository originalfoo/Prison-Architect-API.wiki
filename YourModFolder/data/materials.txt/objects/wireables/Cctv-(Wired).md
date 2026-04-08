##Overview

##Modding

See [Wireables - Modding](Wireables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Wireable:

```
BEGIN Object     
    Name                 Cctv  
    Width                1  
    Height               1  
    ConstructionTime     10.0000  
    Price                -200  
    RenderDepth          2  
    AttachToWall         true
    Group                StaticObject
    BlockedBy            Wall  
    BlockedBy            StaticObject  
    BlockedBy            UtilityStation  
    Sprite               Cctv
    SpriteScale          0.9
    MadeOf               Composite
    Properties           StaticObject
    Properties           Electrical
    Properties           Wired
    Properties           DontAvoid
    Research             Cctv
END
```

##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 