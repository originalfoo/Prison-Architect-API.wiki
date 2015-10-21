> Were you looking for [Callouts](Callouts)-related [`Entity`](Entity \(Callout\)) setting?

##Overview

[![Staff](./ui/toolbar/Staff.png)](Entities) 

The `Entity` property defines an [Object](Objects) as being a person.

##Syntax

The setting is used in `materials.txt` and must be within a [`BEGIN Object ...`](Objects) definition block. It can be used only once per definition block.


```
    Properties Entity
```

##Example Mods

Basic customisations:

* [Improved Staff Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=254672134) - increases `ViewRange` of range of `Workman` and `Gardener` entities
* [Consuela the janitor Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=517565887) - changes sprite of `Janitor` entities

Scripting examples:

* [Tired Armed Guards Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=497223473) - makes `ArmedGuard` get tired and rest in `Armoury`
* [Aviation Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=384096586) - uses entities to create helicopters that fly in prisoners and emergency services!
* [Chad's Drinks Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=373758059) - provides a service engineer that goes round fixing things
* [Developer Utility Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=496092460) - uses entities simply to run scripts (clever use of the fact they don't need constructing)
* [Automated Gang Sorter Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=504869556) - sets prisoner uniform colour based on gang affiliation
* [Prisoner Suppressor Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=507507010) - suppresses prisoners
* [SCP Architect: Euclid Pack Mod](http://steamcommunity.com/sharedfiles/filedetails/?id=531982135) - adds some unusual entities that do unusual things :)

##Notes

Entities can be spawned in the following ways:

* Arrive by `PrisonBus` (`Prisoner` entities only)
* Automatically arrive depending on rooms, reform programmes, etc:
  * `Visitors`, `ParoleLawyer`, `Teacher`, ...
* Direct placement by player via the "Staff" menu
* [Callouts](Callouts)
* Spawned via [`Object.Spawn()`](Object.Spawn\(\))

In order for an entity to appear on the "Staff" menu, you must also define a `Price` and ensure their `ConstructionTime` is `0` or above.

###[`data/`](data)[`scripts/`](scripts)

A fairly large number of additional scripting features become available when you use the `Entity` property. For a full list, see [Entities](Entities).

##See Also

* [`Properties`](Properties) [`Administrator`](Administrator)
* [`Properties`](Properties) [`Guard`](Guard)
* [`Properties`](Properties) [`Staff`](Staff)
* [Entities](Entities) - includes list of scripting features