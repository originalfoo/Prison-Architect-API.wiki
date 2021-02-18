##Overview

The `AutoOrder` setting defines the [`<objectId>`](Objects) to automatically order whenever an object of the type being defined is on the map.

##Syntax

The conditionally-optional setting is used in `materials.txt` and must be within a [`BEGIN Object ...`](Objects) definition block. It can be used only once per definition block.


```
    AutoOrder <objectId>
```

Where `<objectId>` is the value of the [`Name` setting](Name) for the object you want to regularly order, usually a [Consumable](Consumables). 

Must be used in conjunction with [`AutoOrderQuantity`](AutoOrderQuantity) setting.

The object being ordered **must** be placed above the object doing the ordering in the script, or it will not work.

##Example

```
   Begin Object
     Name: Tree
     ...
   END

   Begin Object
      AutoOrder Tree
      AutoOrderQuantity 10
   END
```

##Scripting

The scripting API doesn't expose either setting, however you can define a dummy object with the setting and then spawn it to order items; deleting the dummy item will stop further orders being made. This is useful as it provides a way to bring in supplies in a controllable manner.

**[`data/`](data)[`scripts/`](scripts):**

* [`Object.Spawn()`](Object.Spawn\(\))

##Notes

The item being defined will automatically order the specified quantity of `<objectId>` once per day. It will also place an order as soon as it's first spawned on the map.

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`AutoOrder`](AutoOrder)
  * [`Properties`](Properties) [`SlowDelivery`](SlowDelivery)
* Example Mods:
  * [Improved Workshop Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=514236957) - spawns a dummy object that has these settings in order to bulk-purchase trees whenever more trees are needed.