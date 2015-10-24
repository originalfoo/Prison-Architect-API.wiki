##Overview

This property is unique to the [`Fire` special effect](Fire \(Special Effect\)) and defines how much 'fuel' remains.

##Syntax

```lua
-- get:
local fuel = someFire.Fuel -- <number>

-- set:
someFire.Fuel = <number> -- not tested yet
```

Where `<number>` is a value between `0` and `1`.

##Example

```
-- needs more testing
```

##Notes

When spawned, a `Fire` is given random amount of `.Fuel` and [`.Intensity`](obj.Intensity).

As the `Fire` burns, it consumes `.Fuel` at a rate proportional to it's `.Intensity`.

When `.Fuel` reaches `0`, the fire will go out and de-spawn, leaving behind a [`SmokeGenerator` special effect](SmokeGenerator \(Special Effect\)) in its place.

##See Also

* [`data/`](data)[`scripts/`](scripts):
  * [`.Damage`](obj.Damage)
  * [`.Intensity`](obj.Intensity)
* [Entities](Entities):
  * [`Fireman`](Fireman \(Entity\))
* [Special Effects](Special Effects):
  * [`Fire`](Fire \(Special Effect\))
  * [`SmokeGenerator`](Fire \(Special Effect\))
* [Vehicles](Vehicles):
  * [`FireEngine`](FireEngine \(Vehicle\))