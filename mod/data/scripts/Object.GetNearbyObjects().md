##Overview

This method is a mostly pointless alternative to [`.GetNearbyObjects()`](obj.GetNearbyObjects\(\)).

##Syntax

```lua
local results = Object.GetNearbyObjects( someObj, 'cirteria', range )

-- exactly the same as:
local results = someObj.GetNearbyObjects( 'cirteria', range )
```

Where:

* `someObj` is a map object and is used as the origin point of the search
 * It can also be a named object (no idea yet how to name objects) which is generally only used in campaign scripting
 * If parameter is omitted, it defaults to `this` (the local object reference)
* `'criteria'` is a string defining either:
 * an object type (defined by the `Name` property in `materials.txt`)
 * an object property (any valid `Properties` value from `materials.txt`)
* `range` is a number defining the distance from `someObj` that is searched (probably a square region)

Returns:

* A `table` where keys are objects and their values are the range from `someObj`
* If no results found, the table will be empty

##Notes

The only reasonable use of this function is to search from the location of a _named_ object.

In all other cases you might as well just use [`obj.GetNearbyObjects()`](obj.GetNearbyObjects\(\)) as it gets the same results with easier to read code.