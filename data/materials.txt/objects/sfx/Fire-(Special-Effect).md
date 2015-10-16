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

This is the same fire as used in base game, so it works exactly the same way:

* the fire will spread (affected by [`MadeOf`](MadeOf) setting of surrounding objects)
  * rate at which `Fire` causes [`.Damage`](obj.Damage) also seems to be influenced by what they are `MadeOf`
* people will avoid the fire, workers won't be able to do jobs near it ('_too dangerous_')
* walls and floors will become [`BurntWall`](BurntWall \(Material\)) and [`BurntFloor`](BurntFloor \(Material\)) after prolonged exposure to fire
* the fire will eventually burn itself out, creating [`SmokeGenerator`](SmokeGenerator \(Special Effect\)) objects as it does so
* the fire can be extinguished with water - eg. from fireman hose, sprinklers, etc.

##See Also

* [`SmokeGenerator` (Special Effect)](SmokeGenerator \(Special Effect\))
* [`Sprinkler` (Object)](Sprinkler \(Object\))
* [`FireEngine` (Callout)](FireEngine \(Callout\))
  * [`FireEngine` (Vehicle)](FireEngine \(Vehicle\))
  * [`Fireman` (Entity)](Fireman \(Entity\))
    * [`Hose` (Equipment)](Hose \(Equipment\))
* [`.Damage`](obj.Damage)