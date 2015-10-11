> This property needs more investigation

##Overview

This property seems specific to [CCTV cameras](Cctv \(object\)) and indicates whether the camera is currently active ('watching the room') or not.

> It's possible it also appears on Phone Booths and Door Servos (not checked).

##Syntax

```lua
local state = someCCTV.Active

someCCTV.Active = [true|false] -- untested
```

Values:

* `true` - the camera is active
* `false` - the camera is inactive
* `nil` - the object is not a CCTV camera

##Example

```lua
local find = this.GetNearbyObjects

-- delete all inactive CCTV cameras
for cctv in next, find( 'Cctv', 1000 )
  if not cctv.Active then
    cctv.Delete()
  end
end
```

##Notes

While active, the camera will rotate from side to side (the rotation being limited by adjacent walls) and the fog of war will be cleared for up to 20 tiles in front of the camera. While inactive, the camera will remain stationary and will not clear the fog of war.

> Not yet tested to see what happens when setting the property - does it actually change camera state or is it quickly overwritten by internal game code?

##See Also

* [`obj.Or`](obj.Or)
* [`obj.RotateDir`](obj.RotateDir)
* [`obj.WallCheckTimer`](obj.WallCheckTimer)
* [`obj.Walls`](obj.Walls)
* [`Cctv` (object)](Cctv \(object\))