##Overview

The `Properties` setting applies to most types of definition and is used to define some of the more important properties (some of which are only applicable to certain types of definition).

##Syntax

This optional setting is used in `materials.txt` and must be within a definition block. It can be used multiple times per definition block, once per each applicable `<property>`.

```
    Properties <property>
```

Where `<property>` can be one (per use of the `Properties` setting) of the following:

* [`Administrator`](Administrator) - [Entities only](Entities): Require an `Office` (Room) to work from
* [`BlockMovement`](BlockMovement) 
* [`BuiltOnWall`](BuiltOnWall) 
* [`CanPlaceOnRoad`](CanPlaceOnRoad) - [Objects only](Objects): Can be built on top of roads (eg. `RoadGate`)
* [`CutsceneMarker`](CutsceneMarker) 
* [`DoesNotTire`](DoesNotTire) - [Entities only](Entities): Never get [tired](obj.Energy), never need [rest](obj.RestState)
* [`DontAvoid`](DontAvoid) 
* [`Door`](Door) - Objects only: The object is a door
* [`Electrical`](Electrical) 
* [`Entity`](Entity) - The object is an [Entity](Entities) (person)
* [`ExplodeWhenWet`](ExplodeWhenWet) 
* [`Guard`](Guard) - [Entities only](Entities): The entity is prison security (gives them Prison Keys)
* [`Improvised`](Improvised) - Equipment only: 
* [`Luxuries`](Luxuries) - Equipment only: 
* [`Material`](Material) 
* [`Metal`](Metal) - Equipment only(?): sets of metal detectors
* [`MobileObject`](MobileObject) - laundry basket
* [`Narcotics`](Narcotics) - Equipment only:
* [`NoImport`](NoImport) - Equipment only: 
* [`PrisonersCanWork`](PrisonersCanWork) - Rooms only: ...
* [`Processor`](Processor) 
* [`RangedWeapon`](RangedWeapon) - Equipment only: 
* [`RequiresSector`](RequiresSector) - Rooms only: ...
* [`RoomSpecific`](RoomSpecific) - [Objects only](Objects): Auto-hide on "Objects" menu until suitable room in view
* [`Rubbish`](Rubbish) - [Objects only](Objects): The item will be taken to [`Garbage` (Room)](Garbage \(Room\))
* [`Scriptable`](Scriptable) - [Objects only](Objects): The object is [scriptable](scripts))
* [`Sellable`](Sellable) - [Objects only](Objects): Automatically export the object to Profit $$$
* [`ShelfObject`](ShelfObject) 
* [`SlowDelivery`](SlowDelivery) - The item must be delivered by truck (it won't magically appear in storage)
* [`Smelly`](Smelly) - Equipment only(?): Dogs can smell it
* [`Staff`](Staff) - [Entities only](Entities): The entity is a member of staff (gives then Staff Keys)
* [`StaticObject`](StaticObject) - [Objects only](Objects): The item can be dismantled or dumped
* [`Tools`](Tools) - Equipment only: ?
* [`Uncloneable`](Uncloneable) - prevents the item from being cloned with clone tool
* [`Utility`](Utility) - [Objects only](Objects): The item is a vehicle (can be used by [Callouts](Callouts))
* [`Vehicle`](Vehicle) - [Objects only](Objects)
* [`Weapons`](Weapons) - Equipment only: 
* [`Wired`](Wired) - [Objects only](Objects)

##Example

A `Guard` should (must?) be a member of `Staff` and all people must (should?) be an `Entity`. Oh, and this one `DoesNotTire`. He's an unstoppable machine!

```
    Properties Entity
    Properties Staff
    Properties Guard
    Properties DoesNotTire
```

##Notes

Technically, any type of definition block in `materials.txt` that supports the `Properties` setting can use any of the values listed above. However, you're likely to get very odd results (maybe even game crashes) if you abuse it. That being said, please do experiment and let us know what you find!

##[`data/`](data)[`scripts/`](scripts)[`<objectId>`](Objects)[`.lua`](lua)

The [`.GetNearbyObjects()`](obj.GetNearbyObjects\(\)) method is able to search based on property value, for example you can search for all `Entity` objects, all `Staff` objects and so on.

##See Also

* [Callouts](Callouts)
* [Vehicles](Vehicles)