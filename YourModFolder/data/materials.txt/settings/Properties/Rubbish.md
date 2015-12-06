##Overview

The `Rubbish` property defines an object as being rubbish that will be collected and taken to the [`Garbage` (Room)](Garbage \(Room\)) and later removed from the map via a garbage truck.

##Syntax

The setting is used in `materials.txt` and must be within a [`BEGIN Object ...`](Objects) definition block. It can be used only once per definition block.


```
    Properties Rubbish
```

##Scripting

**[`data/`](data)[`scripts/`](scripts):**

Rubbish objects generally have the following additional properties:

* [`.Age`](obj.Age)
* [`.Garbage`](obj.Garbage)
* [`.Weight`](obj.Weight)

##Notes

Rubbish will usually be collected in to bin bags (stacks) before being taken to the `Garbage` room.

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [Statics](Statics):
    * [`Bin`](Bin \(Static\))
  * [Trash](Trash):
    * ?