##Overview

The `Entity` property defines an [Object](Objects) as being a person.

##Syntax

The setting is used in `materials.txt` and must be within a definition block. It can be used only once per definition block.


```
    Properties
```

Where:

* 

##Example Mods

##Notes

Entities can be spawned in the following ways:

* Arrive by `PrisonBus` (`Prisoner` entities only)
* Direct placement by player via the "Staff" menu
* Spawned via [`Object.Spawn()`](Object.Spawn\(\))

In order for an entity to appear on the "Staff" menu, you must also define a `Price` and ensure their `ConstructionTime` is `0` or above.

##[Scripting](Object Scripting Guide)

A fairly large number of additional scripting features become available when you use the `Entity` property. For a full list, see [Entities](Entities).

##See Also

* [`Properties`](Properties) [`Administrator`](Administrator)
* [`Properties`](Properties) [`Guard`](Guard)
* [`Properties`](Properties) [`Staff`](Staff)
* [Entities](Entities) - includes list of scripting features