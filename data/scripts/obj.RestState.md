> This property needs more investigation
>
> [PA Bug 9969](http://bugs.introversion.co.uk/view.php?id=9969)

##Overview

This property is found on any [`Entity` objects](Entities) which do not have the `DoesNotTire` property in `materials.txt`.

##Syntax

```lua
local state = someEntity.RestState -- string

someEntity.RestState = <number> -- Bug 9969
```

Values:

* `'RestStateRequired'` – they are tired and need rest
* `'RestStateResting'` – they are currently resting
* (unconfirmed) `'RestStateOK'` – they don't currently need rest
* `nil` - either not an entity, or the entity `DoesNotTire`

##Examples

```lua
if this.RestState == 'RestStateResting' then
   -- the entity is currently resting
end
```

##Mods

* [Tired Armed Guards](http://steamcommunity.com/sharedfiles/filedetails/?id=497223473)

##Notes

When setting the value of the property you need to use an integer. Currently not tested to see which integer relates to the various states.

##See Also

* [`obj.Energy`](obj.Energy)
* [`obj.Patrol`](obj.Patrol)
* [`Properties - DoesNotTire`](Properties - DoesNotTire)