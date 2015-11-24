> Were you looking for [Room](Rooms) [`Requirement`](Requirement) [`Indoor`](Indoor) or [`Outdoor`](Outdoor)?

##Overview

[![Foundations](./ui/toolbar/Foundations.png)](Materials) [![Materials](./ui/toolbar/Materials.png)](Materials)

This `IndoorOutdoor` setting is only applicable to [Materials](Materials) and determines whether the material can be placed indoors, outdoors or both.

![IndoorOutdoor](./YourModFolder/data/materials.txt/settings/IndoorOutdoor.png)

##Syntax

This optional setting is used in `materials.txt` and must be within a [`BEGIN Material...`](Materials) definition block. The setting can be used only once per definition block.

```
    IndoorOutdoor <mode>
```

Where `<mode>` is one of the following:

* `0` - both indoor and outdoor
* `1` - outdoor only
* `2` - indoor only (only after foundations fully constructed)

If not specified, it defaults to `0`.

##Example

Indoor only...

```
    IndoorOutdoor 2
```

##Example Mods

##Notes

The only material in the base game that can be built both indoor and outdoor is `ConcreteTile`.

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`MoveCost`](MoveCost)
  * [`Requirement`](Requirement) [`Indoor`](Indoor) - rooms
  * [`Requirement`](Requirement) [`Outdoor`](Outdoor) - rooms