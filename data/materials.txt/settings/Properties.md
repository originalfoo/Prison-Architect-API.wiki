##Overview

The `Properties` setting applies to most types of definition and is used to define some of the more important properties (some of which are only applicable to certain types of definition).

##Syntax

This optional setting is used in `materials.txt` and must be within a definition block. It can be used multiple times per definition block, once per each applicable `<property>`.

```
    Properties <property>
```

Where `<property>` can be one (per use) of the following:

* `Administrator` - Entities only: Require an `Office` (Room) to work from
* `BlockMovement`
* `BuiltOnWall`
* `CanPlaceOnRoad` - Objects only: Can be built on top of roads (eg. `RoadGate`)
* `CutsceneMarker`
* `DoesNotTire` - Entities only: Never get tired, never need rest
* `DontAvoid`
* `Door` - Objects only: The object is a door
* `Electrical`
* `Entity` - The object is an Entity (person)
* `ExplodeWhenWet`
* `Guard` - Entities only: The entity is prison security (gives them Prison Keys)
* `Improvised` - Equipment only: 
* `Luxuries` - Equipment only: 
* `Material`
* `Metal` - Equipment only(?): sets of metal detectors
* `MobileObject` - laundry basket
* `Narcotics` - Equipment only:
* `NoImport` - Equipment only: 
* `PrisonersCanWork` - Rooms only: ...
* `Processor`
* `RangedWeapon` - Equipment only: 
* `RequiresSector` - Rooms only: ...
* `RoomSpecific` - Objects only: Auto-hide on Objects menu until suitable room in view
* `Rubbish`
* `Scriptable` - The object is scriptable (see [Object Scripting Guide](Object Scripting Guide))
* `Sellable`
* `ShelfObject`
* `SlowDelivery`
* `Smelly` - Equipment only(?): Dogs can smell it
* `Staff` - Entities only: The entity is a member of staff (gives then Staff Keys)
* `StaticObject`
* `Tools` - Equipment only: ?
* `Uncloneable` - prevents the item from being cloned with clone tool
* `Utility`
* `Vehicle`
* `Weapons` - Equipment only: 
* `Wired`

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