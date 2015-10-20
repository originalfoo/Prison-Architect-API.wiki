##Overview

![ShopGoods](./ui/menus/objects/consumables/ShopGoods.gif)

![Blue](./ui/menus/objects/consumables/ShopGoods_Blue.png)  
![Green](./ui/menus/objects/consumables/ShopGoods_Green.png)  
![Red](./ui/menus/objects/consumables/ShopGoods_Red.png)  

##Modding

See [Consumables - Modding](Consumables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Consumable:

BEGIN Object     
    Name                 ShopGoods  
    MaxStackSize         10  
    RenderDepth          1  
    Sprite               ShopGoods1  
    StackSprite          StackShopGoods1
    SpriteVariants       3  
    Properties           Material
    Properties           SlowDelivery
    WorkGroup            Shop
END

##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 