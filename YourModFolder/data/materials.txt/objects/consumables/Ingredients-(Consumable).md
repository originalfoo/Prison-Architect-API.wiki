##Overview

![Ingredients](./ui/menus/objects/consumables/Ingredients.gif)

![Cabbage](./ui/menus/objects/consumables/Ingredients_Cabbage.png)  
![Potatoes](./ui/menus/objects/consumables/Ingredients_Potatoes.png)  
![Bacon](./ui/menus/objects/consumables/Ingredients_Bacon.png)  
![Eggs](./ui/menus/objects/consumables/Ingredients_Eggs.png)  

##Modding

See [Consumables - Modding](Consumables#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Consumable:

`BEGIN Object`

* [`Name`](Name) `Ingredients`
* [`MaxStackSize`](MaxStackSize) `20`
* [`RenderDepth`](RenderDepth) `1`
* [`Sprite`](Sprite) `Ingredient1`
* [`StackSprite`](StackSprite) `StackIngredients1`
* [`Properties`](Properties) [`Material`](Material)
* [`Properties`](Properties) [`SlowDelivery`](SlowDelivery)

`END`

##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 