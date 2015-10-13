> Needs further investigation

##Overview

The `Group` setting allows multiple objects to be put in to pre-defined collections.

##Syntax

The setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.

```
    Group <groupId>
```

Where `<groupId>` can be one of the following:

* `Cable` - only contains `ElectricalCable` (though not actually defined in ElectricalCable definition block lol)
* `LargePipe` - large water pipes
* `SmallPipe` - small water pipes
* `StaticObject` - most immovable objects
* `UtilityStation` - large utilities (power generator, water pump)
* `Wall` - walls

##Example

##Notes

The primary use of `Group` seems to be in relation to `BlockedBy` settings which limit where items can be placed or where entities can walk.

It appears that some definitions have hard-coded groups, for example `ElectricalCable` and the various walls (need to check).

Items in the `StaticObject` group almost always also have the `Properties` `StaticObject` setting.

It's not clear what the difference is between the `StaticObject` & `UtilityStation` values for the `Group` and `Properties` settings.

##[Scripting](Object Scripting Guide)

While the `Group` property isn't exposed via the scripting API, it's possible to search for items within specific groups such as `StaticObject` and `UtilityStation` via the [`.GetNearbyObjects()`](obj.GetNearbyObjects\(\)) method. It's not clear whether the method is using `Properties` or `Group` setting in this context.

##See Also

* [`BlockedBy`](BlockedBy)
* [`Properties`](Properties) [`StaticObject`](StaticObject)
* [`Properties`](Properties) [`UtilityStation`](UtilityStation)