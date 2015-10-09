##Overview

This property seems specific to CCTV cameras and indicates whether the camera is currently active ('watching the room') or not.

##Syntax

```lua
local state = obj.Active

obj.Active = [true|false] -- untested
```

Values:

* `true` - the camera is active
* `false` - the camera is inactive
* `nil` - the object is not a Cctv camera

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