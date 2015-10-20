##Overview

`Fire`... does exactly what it says on the tin!

##Modding

The following modding options are available...

###[`data/`](data)[`materials.txt`](materials.txt)

`BEGIN Object`

* [`Name`](Name) `Fire`
* [`MoveSpeedFactor`](MoveSpeedFactor) `0.250000`
* [`Toughness`](Toughness) `10.0000`
* [`MaxStackSize`](MaxStackSize) `-1`
* [`RenderDepth`](RenderDepth) `3`
* [`Sprite`](Sprite) `Fire`

`END`

###[`data/`](data)[`scripts/`](scripts)

```lua
-- create fire
local flames = Object.Spawn( 'Fire', this.Pos.x, this.Pos.y )

-- some time later
flames.Delete() -- remove fire
```

##Notes

Fire is created in the following ways:

* [`Object.Spawn()`](Object.Spawn\(\)) via [`/scripts`](scripts) (see example code above)
* `Prisoner` setting fire to stuff with a `Lighter`
* Water reaching an [`ExplodeWhenWet`](ExplodeWhenWet) object
* Events: `PowerStation` can explode

This is the same fire as used in base game, so it works exactly the same way:

* `Fire` will spread (affected by [`MadeOf`](MadeOf) setting of surrounding objects)
  * `Fire` causes [`.Damage`](obj.Damage) to nearby [Objects](Objects) (rate influenced by `MadeOf`?), [Entities](Entities), [Equipment](Equipment) and [Materials](Materials)
* [Entities](Entities) will avoid the fire, workers won't be able to do jobs near it ('_too dangerous_')
* [Walls and floors](Materials) will become [`BurntWall`](BurntWall \(Material\)) and [`BurntFloor`](BurntFloor \(Material\)) after prolonged exposure to fire
* `Fire` can be extinguished with water from `Hose`, `Sprinkler`, etc.
  * If not extinguished, `Fire` eventually burns itself out and spawns [`SmokeGenerator`](SmokeGenerator \(Special Effect\)) objects

##See Also

* [Special Effects](Special Effects):
  * [`SmokeGenerator`](SmokeGenerator \(Special Effect\))
* [Statics](Statics):
  * [`Sprinkler`](Sprinkler \(Static\))
* [Callouts](Callouts):
  * [`FireEngine`](FireEngine \(Callout\))
* [Vehicles](Vehicles):
  * [`FireEngine`](FireEngine \(Vehicle\))
* [Entities](Entities):
  * [`Fireman`](Fireman \(Entity\))
* [Equipments](Equipments):
  * [`Hose`](Hose \(Equipment\))
* [Materials](Materials):
  * [`BurntFloor`](BurntFloor \(Material\))
  * [`BurntWall`](BurntWall \(Material\))
* [`materials.txt`](materials.txt):
  * [`MadeOf`](MadeOf)