Seen on a `FireEngine` vehicle

* `nil` - no value indicates truck is driving down road
* `Waiting` - Means the vehicle is waiting where it parked (seen on FireEngine)
* `Processing` - Vehicle is un/loading (seen on SupplyTruck)
* `Leaving` - Vehicle is leaving (seen on Ambulance) - possibly only while accelerating from stop (ie. so game knows to accelerate rather than decelerate?)

Assume other values are things like `Arriving` and `Leaving`? Likely to be applicable to all vehicles.

If state == nil and speed == nil then the vehicle is queueing (behind a parked vehicle)

##See Also

* [`data/`](data)[`scripts/`](scripts):
 * [`.Driver`](obj.Driver)
 * [`.ProcessingRoom`](obj.ProcessingRoom)
 * [`.Speed`](obj.Speed)
* [`data/`](data)[`materials.txt`](materials.txt):
 * [Callouts](Callouts)
 * [Vehicles](Vehicles)