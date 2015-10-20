##Overview

![PipeSmall](./ui/menus/objects/consumables/PipeSmall.png)

##Modding

See [Consumables - Modding](Consumables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Consumable:

BEGIN Object     
    Name                 PipeSmall  
    ConstructionTime     1.00000  
    MaxStackSize         10  
    Price                -2  
    RenderDepth          1  
    Group                SmallPipe  
    BlockedBy            LargePipe  
    BlockedBy            SmallPipe  
    BlockedBy            UtilityStation  
    Sprite               PipeSmall  
    StackSprite          StackPipes
    Properties           Utility
    Properties           Material
    Properties           CanPlaceOnRoad
END

##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 