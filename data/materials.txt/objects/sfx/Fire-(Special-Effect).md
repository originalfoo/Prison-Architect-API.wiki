##Overview

`Fire`... does exactly what it says on the tin!

##[`data/`](data)[`materials.txt`](materials.txt)

It's not defined anywhere, it's some sort of internal object.

##[`data/`](data)[`scripts/`](scripts)

```lua
-- create fire
local flames = Object.Spawn( 'Fire', this.Pos.x, this.Pos.y )

-- some time later
flames.Delete() -- remove fire
```

##Notes

This is the same fire as used in base game, so it works exactly the same way:

* the fire will spread (affected by [`MadeOf`](MadeOf) property of surrounding objects)
* walls and floors will become [`BurntWall`](BurntWall \(Material\)) and [`BurntFloor`](BurntFloor \(Material\)) after prolonged exposure to fire
* the fire will eventually burn itself out, creating [`SmokeGenerator`](SmokeGenerator \(Special Effect\)) objects as it does so
* the fire can be extinguished with water - eg. from fireman hose, sprinklers, etc.

##See Also

* [`SmokeGenerator` (Special Effect)](SmokeGenerator \(Special Effect\))