## Overview

This method is available on all [Objects](Objects) and can be used to search for external objects within a defined range of the object that initiates the search.

## Syntax

```lua
local results = someObj.GetNearbyObjects( 'cirteria', range )
```

Where:

* `someObj` is a map object and is used as the origin point of the search
* `'criteria'` is a string defining either:
 * an object type (defined by the [`Name`](Name) value property in `materials.txt`)
 * an object property (any valid [`Properties`](Properties) value from `materials.txt`)
* `range` is a number defining the distance from `someObj` that is searched (probably a square region)

Returns:

* A `table` where keys are objects and their values are the range from `someObj`
* If `someObj` matches the search criteria, it will be included in the `table`
* If no results found, the table will be empty

## Examples

Find nearby `Prisoner` entities:

```lua
local find   = this.GetNearbyObjects -- shortcut
local nearby = 10 -- map tiles

local prisoners = find( 'Prisoner', nearby )

-- iterate each prisoner
for prisoner, range in pairs( prisoners ) do
  -- `prisoner` is an object that you can interact with
  -- `range` the distance from `this.Pos`
end
```

Check if we found something (the quick way!):

```lua
local find   = this.GetNearbyObjects -- shortcut
local nearby = 10 -- map tiles

local prisoners = find( 'Prisoner', nearby )

if next( prisoners ) then
  -- found at least one prisoner
else
  -- found nothing
end
```

Find all nearby [Entities](Entities) of any type (see notes before using this approach):

```lua
local find   = this.GetNearbyObjects -- shortcut
local nearby = 10 -- map tiles

local entities = find( 'Entity', nearby )

-- etc...
```

## Notes

> Prior to Alpha 36, the `range` values returned by this function would be of type `string` instead of `number`. This bug is now fixed so you do not need to wrap ranges in `tonumber()` calls any more :)

For each object found, a global variable will be created (it's name is based on the object [.Type](obj.Type) followed by a number, probably it's `Id.i` but I've not tested). This has a performance impact as PA has to create numerous tables, properties, etc., for each of the discovered objects. The more objects returned, the more globals created and the higher the performance impact of your script on the game.

Note: The global variables mentioned above seem transient in nature, and usually only persist for a few frames (or maybe until the associated map object is removed from the map). They certainly don't persist the save-load cycle.

If using a `Properties`-based search, you should first consider the performance impacts. Even if you want to find multiple object types, it's often best to do multiple searches simply because fewer objects will be returned overall (and thus fewer globals created). If you do use the `Properties`-based approach, consider limiting your search range to just a few tiles. Note also that the `Properties`-based approach will potentially return unknown object types, for example objects defined by other mods and maybe even hitherto unknown vanilla objects.

## See Also

* [`Object.GetNearbyObjects()`](Object.GetNearbyObjects\(\))
* [`Object.GetMaterial()`](Object.GetMaterial\(\))
* [`Name`](Name)
* [`Properties`](Properties)
* [Objects](Objects)

## Useful Practice

```lua
function lookAround(types, cb, range, justOne)
    local count = 0
    if range == "max" then range = 9999 end
    for k, v in pairs(types) do
        local os = this.GetNearbyObjects(v, range)
        for o, distance in pairs( os ) do
            -- print(o.Type)
            count = count + 1
            if cb then
                cb(o)
            end
            if justOne then return o end
        end
    end
    if justOne then
        return nil
    else
        return count
    end
end

```


```lua
local types_guard = {"Guard", "ArmedGuard", "DogHandler", "Sniper"}

local prisoner = lookAround({'Prisoner'}, nil, 5, true)
local guard = lookAround(types_guard, nil, 5, true)
if prisoner and guard then
    prisoner.TargetObject.u = guard.Id.u
    prisoner.TargetObject.i = guard.Id.i
    prisoner.Misbehavior = 5
end

function comeHereG(g)
    if dist(g, this) < range_min then
        -- Already very near
    else
        if g.Damage < 0.5 and g.TargetObject.u <= 0 and g.Carrying.u <= 0 then
            g.PlayerOrderPos.x, g.PlayerOrderPos.y = this.Pos.x, this.Pos.y
        end
    end
end
lookAround(types_guard, comeHereG, 20)


function makeEscape(p)
    if (p.Id.u ~= this.target_id) and not (p.Shackled) and not (p.Damage >= 0.7) then
        p.Misbehavior = 2
    end
end
lookAround({'Prisoner'}, makeEscape, 'max')
```

