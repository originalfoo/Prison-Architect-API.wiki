##Overview

The `MobileObject` setting enables an object to be pushed around by an [Entity](Entity).

##Syntax

The setting is used in `materials.txt` and must be within a `BEGIN Object ...` definition block. It can be used only once per definition block.


```
    Properties MobileObject
```

##Notes

In order to push the object, an entity must be navigated to it and then use code such as the following:

```lua
local function pushObject( object, entity )
  object.Carried.i , object.Carried.u  = entity.Id.i, entity.Id.u
  entity.Carrying.i, entity.Carrying.u = object.Id.i, object.Id.u
end
```

To stop pushing the object, just set the `.i` and `.u` on the left to `-1`.

In your [Update()](Update\(\)) event handler you'll probably want to update the mobile objects' `.Or` to match that of the entity pushing it, this way it will face the right way if direction changes.

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 