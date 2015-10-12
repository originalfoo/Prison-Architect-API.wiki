##Overview

The `Create()` event is called only once per script instance, when the object it is associated with is first created (spawned, constructed or, in the case of Entities, placed) on the map.

##Syntax

```lua
function Create()
  -- your code here
end
```

##Example

```lua
local x, y

function Create()
  x, y = this.Pos.x, this.Pos.y
end
```

##See Also

* [`Update()`](Update\(\))
* [`Object.Spawn()`](Object.Spawn\(\))
* [Object Events](Object Events)
* [Save-Load Cycle Guide](Save-Load Cycle Guide)