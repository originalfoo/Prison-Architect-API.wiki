##Overview

This property allows you to simulate the user left-clicking on an [Entity object](Entities) and then right-clicking on the map to order it to that position. A green line will be shown on the map indicating the path the entity will take.

##Syntax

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

function this.NavigateTo( x, y, showRoute )
  if showRoute then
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