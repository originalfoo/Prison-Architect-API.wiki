> This property needs further investigation

##Overview

This property was only recently discovered. It seems to be available on all entities. It's value is a number. Setting the value has not been tested.

At a guess, the value will either indicate the current walk speed or the default walk speed (not sure which). If current walk speed then [`MoveCost`](MoveCost) (material setting) and [`MoveSpeedFactor`](MoveSpeedFactor) (object setting) will likely be affecting it.

If you find out what this property is, how it works, or which objects it is available on, please let us know!

##See Also

* [`data/`](data)[`scripts/`](scripts):
  * [`.AnimateVelocity`](obj.AnimateVelocity)
  * [`.ApplyVelocity()`](obj.ApplyVelocity\(\))
  * [`.Vel`](obj.Vel)