>Further investigation required

> [PA Bug 10209](http://bugs.introversion.co.uk/view.php?id=10209) - .PlayerOrderPos doesn't work on all entities

##Overview

[![Entities](./ui/toolbar/Staff.png)](Entities)

This property is specific to certain [Entities](Entities) and causes them to move to a new location whilst highlighting the remainder of the route to that location.

##Compatibility

The property only works on certain entities (further testing required)

Confirmed working:

* `Guard`
* `ArmedGuard`
* It's assumed that `Dog` and `DogHandler` will also work, but not yet tested to confirm

Confirmed failing:

* `Prisoner`
* `Workman`
* `Janitor`
* `Warden`
* `Doctor`
* `TruckDriver`

##Syntax

```
local dest = someEntity.PlayerOrderPos -- {x,y}

local x = someEntity.PlayerOrderPos.x
local y = someEntity.PlayerOrderPos.y

someEntity.PlayerOrderPos.x = <number>
someEntity.PlayerOrderPos.y = <number>
```

Values:

* `.PlayerOrderPos` will either be:
 * A table with `.x` and `.y` properties
 * `nil` if not applicable (eg. not an entity, or entity not currently using `.PlayerOrderPos`)
* `.PlayerOrderPos.x` is the x co-ordinate of the destination
* `.PlayerOrderPos.y` is the y co-ordinate of the destination

> Need to test what happens once entity reaches destination - does `.PlayerOrderPos` get deleted, or just it's `.x` and `.y` properties (or do they get set to `nil` or `-1` etc)?

##Example 1

```lua
-- when fake guard placed, spawn real one, order nearby guards to location

function Create()

  -- get our position
  local x, y = this.Pos.x, this.Pos.y

  -- spawn a real Guard
  Object.Spawn( 'Guard', x, y )

  -- order all nearby guards to move here
  local find = this.GetNearbyObjects
  for guard in next, find( 'Guard', 50 ) do
    guard.PlayerOrderPos.x, guard.PlayerOrderPos.y = x, y
  end

  -- delete this fake guard
  this.Delete()

end
```

[Watch a video of the results](https://www.youtube.com/watch?v=GaYJ7t3Kduw). Thanks to DubPub for the example (edited for this guide) and video!

##Example 2

```lua
-- let's enhance this.NavigateTo()

local nt = this.NavigateTo

-- lookup table defining which entity types it works on
local canShowRoute = { Guard = true, ArmedGuard = true }

function this.NavigateTo( x, y, showRoute )
  if showRoute and canShowRoute[ this.Type ] then
    this.PlayerOrderPos.x, this.PlayerOrderPos.y = x, y
    return this.Dest.x == x and this.Dest.y == y -- true if success
  else
    return nt( x, y )
  end
end
```

##Notes

Respects [`BlockedBy`](BlockedBy), [`DontAvoid`](DontAvoid) and [`MoveSpeedFactor`](MoveSpeedFactor) settings in `materials.txt`.

This property can be extremely useful for debugging pathfinding of custom entities due to the fact that it illustrates their path.

To send an entity to a location without showing the path, use `this.NavigateTo()` or `Object.NavigateTo()`.

##See Also

* [`.Dest`](obj.Dest)
* [`.Or`](obj.Or)
* [`.Patrol`](obj.Patrol)
* [`.Pos`](obj.Pos)
* [`.Vel`](obj.Vel)
* [`.ClearRouting()`](obj..ClearRouting\(\))
* [`.NavigateTo()`](.NavigateTo\(\))