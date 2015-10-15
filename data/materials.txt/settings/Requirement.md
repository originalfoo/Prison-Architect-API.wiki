##Overview

The `Requirement` setting applies mandatory requirement to [Rooms](Rooms) - the room will not become active until the specified requirements have been met.

##Syntax

The setting is used in `materials.txt` and must be within a `BEGIN Room ...` definition block. It can be used multiple times per definition block, once for each requirement (each requirement can only be used once, and some of them are not compatible with each other).


```
    BEGIN Requirement <requirement> END
```

Each `<requirement>` is a bit like a block in that it can have multiple settings, however it does not have a `BEGIN ... END` wrapper.

A list of possible requirements is shown below, click for more details and syntax:



##Example

##Notes

###[`data/`](data)[`scripts/`](scripts)

##See Also

* 