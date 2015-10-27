##Overview

The `Sellable` property

##Syntax

The setting is used in `materials.txt` and must be within a `BEGIN Object ...` definition block. It can be used only once per definition block.


```
    ...
```

Where:

* 

##Example

##Notes

When being sold, the [`Price`](Price) of the object is multiplied by `-0.5` (so if `Price` was `-100` it will now be `50`) and then the resulting value is added to the prisons' bank account.

###[`data/`](data)[`scripts/`](scripts)

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`Price`](Price)