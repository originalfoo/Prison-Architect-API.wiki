##Overview

![MailUnsorted](./ui/menus/objects/consumables/MailUnsorted.png)

##Modding

See [Consumables - Modding](Consumables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Consumable:

BEGIN Object     
    Name                 MailUnsorted
    RenderDepth          1  
    MaxStackSize         10
    Sprite               MailUnsorted
    StackSprite          StackMailUnsorted
    Properties           Material    
    Properties           RoomSpecific
    WorkGroup            MailRoom
    Properties           SlowDelivery
    Properties           Uncloneable
END

##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 