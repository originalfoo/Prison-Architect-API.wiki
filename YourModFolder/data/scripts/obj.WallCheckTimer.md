> This property is not fully tested

##Overview

This property is only found on [CCTV cameras](Cctv \(object\)) and determines when the adjacent walls will be rechecked to determine the available rotation arc of the camera.

##Syntax

```lua
local value = obj.WallCheckTimer -- number or nil

obj.WallCheckTimer = value -- untested
```

Values:

* `<number>` - amount of time (in game seconds = prison minutes) until the walls are rechecked
* `nil` - object is not a CCTV camera

##Example

##Notes

When the counter reaches `0` the camera will recheck the configuration of adjacent walls via the `obj.Walls` property. The available rotation arc will then be determined as follows:

* 360° - camera is not next to any walls (not tested)
* 180° - camera only has walls on one side
* 45° - camera is in the corner between two walls
* 0° - camera between two parallel walls

##See Also

* [`Cctv` (object)](Cctv \(object\))
* [`obj.Active`](obj.Active)
* [`obj.Or`](obj.Or)
* [`obj.RotateDir`](obj.RotateDir)
* [`obj.Walls`](obj.Walls)