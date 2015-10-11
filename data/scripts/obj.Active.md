> This property needs more investigation

##Overview

This property seems specific to [CCTV cameras](Cctv \(object\)) and indicates whether the camera is currently active ('watching the room') or not.

_Note: It's possible it also appears on Phone Booths and Door Servos (not checked)._

##Syntax

```lua
local state = obj.Active

obj.Active = [true|false] -- untested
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

Not yet tested to see what happens when setting the property - does it actually change camera state or is it quickly overwritten by internal game code?

##See Also

* [`Cctv` (object)](Cctv \(object\))
* [`obj.RotateDir`](obj.RotateDir)
* [`obj.WallCheckTimer`](obj.WallCheckTimer)