##Overview

The `Properties` setting applies to most types of definition and is used to define some of the more important properties (some of which are only applicable to certain types of definition).

##Syntax

This optional setting is used in `materials.txt` and must be within a definition block. It can be used multiple times per definition block, once per each applicable `<property>`.

```
    Properties <property>
```

Where `<property>` can be one (per use of the `Properties` setting) of the following:

* [`Administrator`](Administrator) - Entities only: Require an `Office` (Room) to work from
* [`BlockMovement`](BlockMovement) 
* [`BuiltOnWall`](BuiltOnWall) 
* [`CanPlaceOnRoad`](CanPlaceOnRoad) - Objects only: Can be built on top of roads (eg. `RoadGate`)
* [`CutsceneMarker`](CutsceneMarker) 
* [`DoesNotTire`](DoesNotTire) - Entities only: Never get tired, never need rest
* [`DontAvoid`](DontAvoid) 
* [`Door`](Door) - Objects only: The object is a door
* [`Electrical`](Electrical) 
* [`Entity`](Entity) - The object is an Entity (person)
* [`ExplodeWhenWet`](ExplodeWhenWet) 
* [`Guard`](Guard) - Entities only: The entity is prison security (gives them Prison Keys)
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
* [`RoomSpecific`](RoomSpecific) - Objects only: Auto-hide on Objects menu until suitable room in view
* [`Rubbish`](Rubbish) 
* [`Scriptable`](Scriptable) - The object is scriptable (see [Object Scripting Guide](Object Scripting Guide))
* [`Sellable`](Sellable) 
* [`ShelfObject`](ShelfObject) 
* [`SlowDelivery`](SlowDelivery) 
* [`Smelly`](Smelly) - Equipment only(?): Dogs can smell it
* [`Staff`](Staff) - Entities only: The entity is a member of staff (gives then Staff Keys)
* [`StaticObject`](StaticObject) 
* [`Tools`](Tools) - Equipment only: ?
* [`Uncloneable`](Uncloneable) - prevents the item from being cloned with clone tool
* [`Utility`](Utility) 
* [`Vehicle`](Vehicle) 
* [`Weapons`](Weapons) - Equipment only: 
* [`Wired`](Wired) 

##Example

A `Guard` should (must?) be a member of `Staff` and all people must (should?) be an `Entity`. Oh, and this one `DoesNotTire`. He's an unstoppable machine!

```
    Properties Entity
    Properties Staff
    Properties Guard
    Properties DoesNotTire
```

##Notes



##[Scripting](Object Scripting Guide)

The [`.GetNearbyObjects()`](obj.GetNearbyObjects\(\)) method is able to search based on property value, for example you can search for all `Entity` objects, all `Staff` objects and so on.
##See Also

* 