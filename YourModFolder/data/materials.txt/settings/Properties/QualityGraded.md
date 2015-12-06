##Overview

The `QualityGraded` property indicates that a [Room](Rooms), most commonly a [`Housing`](Housing) room, is quality graded.

Note: This property was added in PA Update 1.

##Syntax

The setting is used in `materials.txt` and must be within a [`BEGIN Room ...`](Rooms) definition block. It can be used only once per definition block.


```
    Properties QualityGraded
```

##Example Mods


##Scripting

**[`data/`](data)[`scripts/`](scripts):**

It's not currently possible to determine the quality grading of rooms via the scripting API.

##Notes

In the base game, quality grading is currently only applied to accommodation, and as such the room will have the following additional setting:

* [`Properties`](Properties) [`Housing`](Housing)

##See Also

* 