##Overview

Defines map co-ordinates of an object, etc.

##Syntax

The value of applicable properties will be a table with two fields, `.x` and `.y`:

```lua
{ x = <x>, y = <y> }
```

Where `<x>` and `<y>` are numbers specifying the map co-ordinates.

##Example

```lua
local x, y = this.Pos.x, this.Pos.y
```

##See Also

* [Direction type](Direction type)
* [Velocity type](Velocity type)