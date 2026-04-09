##Overview

The `Properties` setting sets flags on items in materials.txt (and sometimes also needs.txt). It must appear in a definition block and can be used multiple times, once per flag being added.

##Syntax

This optional setting is used in `materials.txt` (and sometimes `needs.txt`) and must be within a definition block. It can be used multiple times per definition block, once per `<flag>`.

```
    Properties <flag>
```

Where `<flag>` defines the flag to associate with the item being defined:

* [`Administrator`](Administrator) - [Entities](Entities): Require an [`Office` room](Office \(Room\)) to work from, can do [research](research.txt)
* [`AutoCharge`](AutoCharge) - **[`needs.txt`](needs.txt)**: The need automatically increases
* [`BlockMovement`](BlockMovement) - [Materials](Materials) or [Objects](Objects): Entities can't move through the item
* [`BuiltOnWall`](BuiltOnWall) - [Objects](Objects): Must be built on a wall (eg. `ShopFront`)
* [`CanPlaceOnRoad`](CanPlaceOnRoad) - [Objects](Objects): Can be built on top of roads (eg. `RoadGate`)
* [`CutsceneMarker`](CutsceneMarker) 
* [`DiningArea`](DiningArea) - [Rooms](Rooms): Used as a dining area during "Eat" regime slots (eg. Canteen or Nursery)
* [`DoesNotTire`](DoesNotTire) - [Entities](Entities): Never get [tired](obj.Energy), never need [rest](obj.RestState)
* [`DontAvoid`](DontAvoid) - [Objects](Objects): Pathfinder will not avoid the object (eg. `MetalDetector`)
* [`Door`](Door) - [Objects](Objects): The object is a door
* [`Electrical`](Electrical) - [Objects](Objects): Requires direct connection to `ElectricalCable` in order to function
* [`Entity`](Entity) - [Objects](Objects): An [Entity](Entities) (person) which can navigate around the map, perform jobs, etc.
* [`ExplodeWhenWet`](ExplodeWhenWet) - [Objects](Objects): Explodes if it comes in to contact with water (eg. from a shower, broken sink, sprinkler, etc) resulting in a [`Fire`](Fire \(Special Effect\))
* [`Guard`](Guard) - [Entities](Entities): A prison guard (also gives them Prison Keys)
* [`Housing`](Housing) - [Rooms](Rooms): Housing for prisoners (eg. a cell, dormitory, etc)
* [`Improvised`](Improvised) - Equipment only: 
* [`Luxuries`](Luxuries) - Equipment only: Satisfies the luxuries need of the prisoner holding it
* [`Material`](Material) 
* [`Metal`](Metal) - Equipment only(?): sets of metal detectors
* [`MobileObject`](MobileObject) - laundry basket
* [`MothersOnly`](MothersOnly) - [Rooms](Rooms): Only mothers allowed
* [`Narcotics`](Narcotics) - Equipment only: Prisoners can get overdosed
* [`NoImport`](NoImport) - Equipment only:
* [`PrisonersCanWork`](PrisonersCanWork) - Rooms only: ...
* [`Processor`](Processor) 
* [`QualityGraded`](QualityGraded) - [Rooms](Rooms): Room quality is graded (see also: [`Grading ... *`](Grading) and `Properties` [`Housing`](Housing))
* [`RangedWeapon`](RangedWeapon) - Equipment only: 
* [`RequiresSector`](RequiresSector) - Rooms only: ...
* [`RoomSpecific`](RoomSpecific) - [Objects](Objects): Auto-hide on "Objects" menu until suitable room in view
* [`Rubbish`](Rubbish) - [Objects only](Objects): The item will be taken to [`Garbage` (Room)](Garbage \(Room\))
* [`Scripted`](Scripted) - [Objects](Objects): The object is [scriptable](scripts))
* [`Sellable`](Sellable) - [Objects](Objects): Automatically export the object to Profit $$$
* [`ShelfObject`](ShelfObject) 
* [`SlowDelivery`](SlowDelivery) - The item must be delivered by truck (it won't magically appear in storage)
* [`Smelly`](Smelly) - Equipment only(?): Dogs can smell it
* [`Staff`](Staff) - [Entities only](Entities): The entity is a member of staff (gives then Staff Keys)
* [`StaticObject`](StaticObject) - [Objects only](Objects): The item can be dismantled or dumped
* [`Tools`](Tools) - Equipment only: Can be used to make tunnels
* [`Uncloneable`](Uncloneable) - prevents the item from being cloned with clone tool
* [`Utility`](Utility) - [Objects](Objects): Move from objects menu to utilities menu, also visible in utilities view
* [`Vehicle`](Vehicle) - [Objects](Objects): A vehicle that can drive down the road (can also be used by [Callouts](Callouts))
* [`Weapons`](Weapons) - [Equipments](Equipments): Can be used as a weapon
* [`Wired`](Wired) - [Objects](Objects): Enables wired connections
* [`WomenOnly`](WomenOnly) - [Rooms](Rooms): Only female prisoners allowed

##Example

A `Guard` should (must?) be a member of `Staff` and all people must (should?) be an `Entity`. Oh, and this one `DoesNotTire`. He's an unstoppable machine!

```
    Properties Entity
    Properties Staff
    Properties Guard
    Properties DoesNotTire
```

You'll be glad to know that if you try defining a custom Guard in your mod, the game will likely crash (guaranteed to crash when using the `Guard` and `Scripted` properties together).

##Notes

Technically, any type of definition block in `materials.txt` that supports the `Properties` setting can use any of the values listed above. However, you're likely to get very odd results (maybe even game crashes) if you abuse it. That being said, please do experiment and let us know what you find!

###[`data/`](data)[`scripts/`](scripts)

The [`.GetNearbyObjects()`](obj.GetNearbyObjects\(\)) method is able to search based on property value, for example you can search for all `Entity` objects, all `Staff` objects and so on.

##See Also

* [Callouts](Callouts)
* [Vehicles](Vehicles)