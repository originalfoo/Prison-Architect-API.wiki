> To avoid confusion with actual [_Materials_](Materials) (terrain, floor and building materials, etc.), we refer to _Objects_ that use [`Properties`](Properties) [`Material`](Material) as "[Consumables](Consumables)" throughout the entirety of this wiki.

##Overview

The `Material` property is used to classify an [Object](Objects) as being a [Consumable](Consumables) resource.

##Syntax

The setting is used in `materials.txt` and must be within a `BEGIN Object ...` definition block. It can be used only once per definition block.


```
    Properties Material
```

##Example

##Notes

###[`data/`](data)[`scripts/`](scripts)


##See Also

* [Materials](Materials) - actual materials are defined in `BEGIN Material ...` blocks