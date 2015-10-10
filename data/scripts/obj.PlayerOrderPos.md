##Overview

This property allows you to simulate the user left-clicking on an [Entity object](Entities) and then right-clicking on the map to order it to that position. A green line will be shown on the map indicating the path the entity will take.

The video below shows an example where a [Guard](Guard \(Entity\)) was scripted so that when placed it would locate all other guards and set their `.PlayerOrderPos` to the `.Pos` of the guard that was just placed.

https://www.youtube.com/watch?v=GaYJ7t3Kduw

##Syntax

##Example

```lua
-- let's enhance this.NavigateTo()

local nt = this.NavigateTo

function this.NavigateTo( x, y, show )
  if show then
    this.PlayerOrderPos.x, this.PlayerOrderPos.y = x, y
  else
    return nt( x, y )
  end
  return this.Dest.x == x and this.Dest.y == y
end
```

##Notes

This property can be extremely useful for debugging pathfinding of custom entities due to the fact that it illustrates their path.

To send an entity to a location without showing the path, use `this.NavigateTo()` or `Object.NavigateTo()`.

##See Also

* `obj.Dest`
* `obj.Or`
* `obj.Pos`
* `obj.Vel`
* `this.ClearRouting()`
* `this.NavigateTo()`
* `Object.ClearRouting()`
* `Object.NavigateTo()`