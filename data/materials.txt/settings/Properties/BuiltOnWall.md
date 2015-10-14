##Overview

The `BuiltOnWall` property indicates that the object must be built on a wall. The `ShopFront` object is a good example.

The property appears to be specific to [Objects](Objects) that the user can manually place on the map, in particular [Statics](Statics) and [Utilities](Utilities).

##Syntax

The setting is used in `materials.txt` and must be within an `Object` definition block. It can be used only once per definition block.


```
    Properties BuiltOnWall
```

##Example Mods

##Notes

Obviously, make sure your definition doesn't have `BlockedBy Wall` in it.

##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

##See Also

* [`BlockedBy`](BlockedBy) [`Wall`](Groups)