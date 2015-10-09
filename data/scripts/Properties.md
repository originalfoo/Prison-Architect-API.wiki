## Overview

Each object (defined in `[materials.txt](materials.txt)`) has a range of properties depending on the type of object. For example, Entity objects will have some specific properties that aren't found in Utility objects.

All possible properties are listed in the sidebar. To find out which properties are available on standard game objects, see ??

## Local object properties

You can access the properties of the map object your script is associated with via `[this](this)`, for example:

```lua
local x, y = this.Pos.x, this.Pos.y

this.Pos.x = x + 2 -- move to tiles to the right
```

## External object properties

To access the properties of any other object, you must first obtain a reference to that object. This is done via either of the `GetNearbyObjects` functions:

* `[this.GetNearbyObjects()](this.GetNearbyObjects\(\))` -- find objects near the local object
* `[Object.GetNearbyObjects()](Object.GetNearbyObjects\(\))` -- find objects near some other object

Both functions return a table where the _keys are objects_ and the _values are distances_ from the search origin to that object.

For example, if you wanted to shift the position of all nearby Prisoners two tiles to the right, you could do:

```lua
-- create a shortcut to the function for cleaner/faster code
local Find = this.GetNearbyObjects

for prisoner in next, Find( 'Prisoner', 5 ) do
  prisoner.Pos.x = prisoner.Pos.x + 2
end
```