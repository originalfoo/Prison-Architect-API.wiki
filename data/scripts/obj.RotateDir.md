> This property requires more investigation

##Overview

The `RotateDir` property is only found on [CCTV cameras](Cctv \(object\)) and defines which direction the camera is rotating in, if any.

> Does it also define speed of rotation?

##Syntax

##Example

##Notes

The camera will only rotate when it is `.Active` (and `.Powered`?).

The rotation arc is limited by adjacent `.Walls` and is periodically refreshed based on `.WallCheckTimer`.

When the camera reaches the limit of its rotation arc, its `.RotateDir` will be updated to make it rotate in the opposite direction.

##See Also

* [`Cctv` (object)](Cctv \(object\))
* [`obj.Active`](obj.Active)
* [`obj.Or`](obj.Or)
* [`obj.WallCheckTimer`](obj.WallCheckTimer)
* [`obj.Walls`](obj.Walls)