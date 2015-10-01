## Overview

Get a list of nearby objects and their distance from [`this`](this)

## Syntax

```lua
local list = this.GetNearbyObjects( objType, rangeInTiles )
```

List will be a table where _keys_ are direct references to objType objects and _values_ will be numeric distance, in tiles, from `this`.

_Note: In PA Alpha 35 and earlier the distance values were returned as strings. That bug was fixed in PA Alpha 36._

## Example

```lua
-- get a list of nearby prisoners
local prisoners = this.GetNearbyObjects( "Prisoner", 50 )

for prisoner, distance in pairs( prisoners ) do
  if prisoner.Misbehaving then
    -- do something
  end
end
```

## Notes

Use `this.GetNearbyObjects()` sparingly as it's quite an expensive to call the function and process the results, especially if there are lots of objects returned.

For each object returned, a new global variable will be created in the scope of your script instance as an additional reference to the object. It's likely this is an attempt by IV to mitigate performance issues associated with excessive calls to the function.

The returned objects are similar to `this` in that they provide direct access to the object's properties which you gan get and set, in addition to the small library of utility functions found on all objects.

See  for a list of `objType` names and their corresponding properties.

## See also

* [Standard Game Objects] - list of standard `objType` names plus properties of their associated objects
* [`this`](this) - list of utility functions found on all direct references to a map object
* [`Object.GetNearbyObjects()`](Object.GetNearbyObjects\(\)) - alternate function that allows specification of a different point of origin for the search