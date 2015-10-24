##Overview

This property is unique to the [`Fire` special effect](Fire \(Special Effect\)) and defines the intensity at which it burns.

##Syntax

```lua
-- get:
local intensity = someFire.Intensity -- <number>

-- set:
someFire.Intensity = <number> -- not tested yet
```

Where `<number>` is a value between `0` and `1`.

##Example

```
-- needs more testing
```

##Notes

When spawned, a `Fire` is given random amount of [`.Fuel`](obj.Fuel) and `.Intensity`.

As the `Fire` burns, it consumes `.Fuel` at a rate proportional to it's `.Intensity`.

The `.Intensity` increases a little shortly after fire starts. As `.Fuel` starts to run out, the `.Intensity` will also decrease.

The higher the `.Intensity`, the more likely the fire is to spread to the surrounding area. The [`MadeOf`](MadeOf) setting on objects influences the rate of spread.

When `.Fuel` reaches `0`, the fire will go out (`Intensity` drops to `0`) and de-spawn, leaving behind a [`SmokeGenerator` special effect](SmokeGenerator \(Special Effect\)) in its place.

##See Also

* [`data/`](data)[`scripts/`](scripts):
  * [`.Damage`](obj.Damage)
  * [`.Fuel`](obj.Fuel)
* [`data/`](data)[`materials.txt`](materials.txt):
  * [`MadeOf`](MadeOf)
* [Entities](Entities):
  * [`Fireman`](Fireman \(Entity\))
* [Special Effects](Special Effects):
  * [`Fire`](Fire \(Special Effect\))
  * [`SmokeGenerator`](Fire \(Special Effect\))
* [Vehicles](Vehicles):
  * [`FireEngine`](FireEngine \(Vehicle\))