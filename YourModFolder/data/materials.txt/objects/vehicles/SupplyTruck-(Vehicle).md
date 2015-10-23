##Overview

The `SupplyTruck` vehicle services three rooms:

* [`Deliveries` room](Deliveries \(Room\)) - delivery of new resources
* [`Garbage` room](Garbage \(Room\)) - collection of [`Garbage`](Garbage)
* [`Exports` room](Exports \(Room\)) - collection of [`Sellable`](Sellable) items

##Modding

See [Vehicles - Modding](Vehicles#modding) for details on how to change menu, icon, sprites and settings.

For reference here is the definition of this Vehicle:

`BEGIN Object`

* [`Name`](Name) `SupplyTruck`
* [`Width`](Width) `2`
* [`Height`](Height) `8`
* [`MaxStackSize`](MaxStackSize) `-1`
* [`NumSlots`](NumSlots) `8`
* [`Sprite`](Sprite) `SupplyTruck`
* [`SpriteScale`](SpriteScale) `1.2`
* [`Properties`](Properties) [`Vehicle`](Vehicle)

`END`

##Notes

It is advisable to have `Deliveries`, `Garbage` and `Exports` rooms spaced apart (vertically) by at least 1.5 truck-lengths to ensure maximum chance that all three rooms can be serviced at the same time.

Note: The trucks will park parallel to the southern-most end of the room.

Any [`RoadGate` doors](RoadGate \(Door\)) should also be 1.5 or more tuck lengths away from those rooms other wise a parked truck will cause the gates to remain open, allowing prisoners to escape.

##See Also

* [Entities](Entities):
  * [`TruckDriver`](TruckDriver \(Entity\))
  * [`Workman`](Workman \(Entity\))
* [Rooms](Rooms):
  * [`Deliveries`](Deliveries \(Room\))
  * [`Garbage`](Garbage \(Room\))
  * [`Exports`](Exports \(Room\))