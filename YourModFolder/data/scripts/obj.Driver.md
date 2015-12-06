seen on `SupplyTruck` vehicle - the .i, .u of the truck driver entity

the driver isn't on truck when it drives down road; truck must spawn entity when .State = Processing, storing entity id as .Driver so entity can be despawned when un/loading is completed.

##See Also

* [`data/`](data)[`scripts/`](scripts):
 * [`.ProcessingRoom`](obj.ProcessingRoom)
 * [`.Speed`](obj.Speed)
 * [`.State`](obj.State)
* [`data/`](data)[`materials.txt`](materials.txt):
 * [Callouts](Callouts)
 * [Vehicles](Vehicles)