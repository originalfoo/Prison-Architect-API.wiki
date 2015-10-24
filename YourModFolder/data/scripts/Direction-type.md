##Overview

Defines direction (or orientation, a.k.a rotation) of an object, etc.

##Syntax

The value of applicable properties will be a table with two fields, `.x` and `.y`:

```lua
{ x = <x>, y = <y> }
```

Where `<x>` and `<y>` are numbers specifying the direction as points on a cartesian axis from the origin of the object.

##Example

```lua
local ox, oy = this.Or.x, this.Or.y
```

##Notes

##See Also

* [Location type](Direction type)
* [Velocity type](Velocity type)