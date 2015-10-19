> This property is not fully tested

##Overview

This property can be used to determine if there are walls adjacent to an object, and if so which sides of the object the walls are on.

##Syntax

##Example

##Notes

If an object has the `AttachToWall` setting (set to `true`), you can use the `obj.Walls` property in conjunction with `obj.Or` and `obj.Pos` to determine a more precise location of your object (as it will be shifted from `obj.Pos` depending on the `obj.Or` and `obj.Walls` values).

##See Also

* obj.AnimateRotation
* obj.Or
* obj.Pos
* obj.WallCheckTimer