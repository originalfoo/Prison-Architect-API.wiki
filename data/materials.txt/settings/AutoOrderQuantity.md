##Overview

The `AutoOrderQuantity` setting defines the number of units you want the object being defined to regularly order.

##Syntax

The conditionally-optional setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.


```
    AutoOrderQuantity <number>
```

Where `<number>` is the number of units to order.

Must be used in conjunction with [`AutoOrder'](AutoOrder) setting.

##Example

```
    AutoOrder Tree
    AutoOrderQuantity 10
```

##Example Mods

* [Improved Workshop Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=514236957) - spawns a dummy object that has these settings in order to bulk-purchase trees whenever more trees are needed.

##Notes

The item being defined will automatically order the specified quantity of the specified item type once per day. It will also place an order as soon as it's first spawned on the map.

##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

The scripting API doesn't expose either setting, however you can define a dummy object and then spawn it if you want to programmatically order items.

##See Also

* [`AutoOrder`](AutoOrder)
* [`Properties`](Properties) [`SlowDelivery`](SlowDelivery)