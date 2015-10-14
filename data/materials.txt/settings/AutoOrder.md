##Overview

The `AutoOrder` setting defines the id of whatever it is you want the object being defined to regularly order.

##Syntax

The conditionally-optional setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.


```
    AutoOrder <id>
```

Where `<id>` is the value of the `Name` setting for the object you want to regularly order. 

Must be used in conjunction with [`AutoOrderQuantity`](AutoOrderQuantity) setting.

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

* [`AutoOrderQuantity`](AutoOrderQuantity)
* [`Properties`](Properties) [`SlowDelivery`](SlowDelivery)