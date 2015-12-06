> Were you looking for [`research.txt`](research.txt): [`Admin`](Admin \(research.txt\))?

[![Entities](./ui/toolbar/Staff.png)](Entities)

##Overview

The `Administrator` setting is only applicable to [Entities](Entities) and indicates that they require an [`Office` (Room)](Office \(Room\)) to work from, and are capable of performing [research](research.txt).

##Syntax

The setting is used in `materials.txt` and must be within a [`BEGIN Object ...`](Object) definition block which also contains `Properties` `Entity`. It can be used only once per definition block.


```
    Properties Administrator
```

##Scripting

There is currently no way for scripts to directly determine if an object has this property, however there are some workarounds...

**[`data/`](data)[`scripts/`](scripts):**

Administrators will have an [`.Office`](obj.Office) property, which contains the `i` and `u` id's of the office they are assigned to.

Administrators also usually have a `Clipboard` which can be found via the [`.Equipment`](obj.Equipment) property, or maybe the [`.Carrying`](obj.Carrying) property (not sure which).

You might be able to work out if they are researching by looking at their [`.Tooltip`](obj.Tooltip) property, which might be something like `nameplate_researching`.

##Example Mods

##Notes

`Administrator` entities usually have the following additional settings:

* [`Equipment`](Equipment) `Clipboard` - some sort of status symbol for admin staff
* [`Properties`](Properties) [`Entity`](Entity) - because administrators are people too!
* [`Properties`](Properties) [`Staff`](Staff) - give them staff keys

They are able to perform research, if specified in [`research.txt`](research.txt): [`Admin`](Admin \(research.txt\)), but only if they have their own [`Office` (Room)](Office \(Room\)).

##See Also

* [`data/`](data)[`materials.txt`](materials.txt):
  * [`Properties`](Properties) [`Entity`](Entity)
  * [`Properties`](Properties) [`Staff`](Staff)
  * [Entities](Entities):
    * [`Accountant`](Accountant \(Entity\))
    * [`Chief`](Chief \(Entity\))
    * [`Foreman`](Foreman \(Entity\))
    * [`Lawyer`](Lawyer \(Entity\))
    * [`Psychologist`](Psychologist \(Entity\))
    * [`Warden`](Warden \(Entity\))
  * [Rooms](Rooms):
    * [`Office` (Room)](Office \(Room\))
  * [Equipments](Equipments):
    * Clipboard
* [`data/`][`research.txt`](research.txt):
  * [`Admin`](Admin \(research.txt\))
* [`data/`](data)[`scripts/`](scripts):
  * [`.Office`](obj.Office)
  * [`.Equipment`](obj.Equipment)